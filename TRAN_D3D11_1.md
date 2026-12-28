# GL_snack → Direct3D 11.1 移植與重寫方案

> 狀態：手寫實作規格；本文定義資料結構、函式契約、D3D11 呼叫順序與驗收條件，不提供可直接取代實作者工作的完整程式實作。尚未實作遊戲重寫、編譯或實機測試。  
> 本次規格重整基準：`main`，起始 HEAD `be7706aa26fb1a53ea3ab10037cf0d8eea2acd30`；本次只修改設計文件，不修改遊戲程式碼。  
> 原始專案根目錄檔案：`README.md`、`snake.c`、`TRAN_D3D11_1.md`。  
> 額外參考：`einekuhmachtmuh/silk` 的 `native-d3d11-stable-0.0:docs/D3D_11_1_OPT_GUIDE`，blob `7b922010f1f23183116b6767f65bd9d22f796e9c`。只採用與本遊戲 workload 相符的 API／量測原則，不移植該專案的 solver、hosiery 或其他專屬設計。  
> 目標：以 MSYS2 UCRT64 / MinGW-w64 GCC 編譯 Windows x64 程式；以 D3D11 Feature Level 11_1 為首要目標；以固定格點模擬 2D 貪吃蛇，但以具厚度的 3D 蛇節呈現，使用俯瞰視角，berry 繼續使用立方體。

---

## 1. 決策摘要

建議採用以下方向，不在原程式上逐行修補：

1. **遊戲邏輯保留整數格點，不做 3D 物理碰撞。** 蛇仍在 35 × 27 的 2D 格點移動；3D 僅是呈現層。一次有效的格點自撞會閉合成至少四個頂點的正交迴路，但頂點數沒有四點上限；這個下界只作幾何必要條件，不取代以 occupancy bitset 對下一個格點做精確判斷。
2. **取消動態節點配置與指標鏈結。** 用固定容量 ring buffer 保存蛇節位置，用 occupancy bitset 記錄格點是否被佔用；全盤容量為 945 格，遊戲核心不需要 `malloc`。
3. **模擬、輸入、渲染分離。** `game_step()` 只改變遊戲狀態；Win32 負責訊息與時間；D3D11 renderer 只讀取狀態並繪圖。遊戲核心不可呼叫 Win32 或 D3D11。
4. **以一份立方體 mesh + instance buffer 畫所有蛇節與 berry。** 使用 `DrawIndexedInstanced`，不是每一節蛇身建立一套 vertex/index buffer 或 COM resource。
5. **蛇頭與身體使用同一個顏色。** 建議先用單一淺色（例如近白／淺青灰），berry 保留紅色；以暗色棋盤底面和明暗面法線呈現立體感。不要保留舊版灰色蛇頭、白色身體的差異。
6. **以 11_1 為預設要求，將 11_0 降級視為明確的相容模式。** 不能把「建立 device 成功」誤當成「已取得 Feature Level 11_1」；必須檢查回傳的 feature level。
7. **部署目標先定為 Windows 10/11 x64。** 「可獨立於 MSYS2 執行」的定義是執行時不依賴 MSYS2 安裝目錄或 MSYS2 DLL，不代表可脫離 Windows 自身的 UCRT、D3D11、DXGI 等系統元件。

本方案只保留貪吃蛇本身、3D 外觀，以及能由本 workload 證明值得保留的優化。核心原則是先讓實作者手寫並驗證每個模組，再連接 renderer；本文件提供精確規格而非自動產生整份 source。低層級優化採 workload-driven 原則：固定資源、少量 draw、一次連續 instance upload、flip-model presentation、固定步長與可重現量測；不因 Feature Level 11_1 支援某功能就強行使用。硬體分析以 Haswell HD Graphics 4400 為參照，但 Windows D3D11 的實際命令轉譯由 Intel WDDM driver 負責，Mesa 原始碼只作為可公開檢查的同代硬體 driver 結構參照。

## 2. 原始程式檢查結果

### 2.1 現況與程式邊界

目前 `snake.c` 把下列責任放在同一個 translation unit：

- Win32 window class、window、message pump、鍵盤訊息及 timer。
- WGL/OpenGL context、pixel format、繪圖與 buffer swap。
- 遊戲狀態、方向輸入、蛇身節點、berry 產生、碰撞及速度。
- 全域可變狀態和錯誤處理。

目前沒有 Makefile、測試程式、獨立遊戲核心或 renderer 模組。README 的舊建置方式為 `-O3 -ffast-math`，並連結 `opengl32`、`gdi32`，以 `-mwindows` 建立 GUI 程式。新方案應移除 OpenGL，而非把 OpenGL 和 D3D11 長期並存。

目前的蛇身資料是：

```c
node snake[200];
node *head;
node *tail;
```

這是靜態儲存期陣列，不是 heap allocation。因此，原始程式的主要風險不能簡化成「malloc 遺漏 free」。

### 2.2 碰撞演算法：至少四個頂點的下界、可用範圍與現行缺陷

本次更正後採用的幾何前提是：**一次有效的格點自撞所閉合的正交路徑，至少有四個頂點（≥ 4），不是恰好四個頂點。** 這裡的頂點是沿蛇身中心格點路徑及新移動邊形成的閉合正交迴路的轉角；它不是整條蛇佔用單位方格聯集的完整外邊界頂點數，兩者不可混為一談。

其必要條件可由遊戲不變量推出：

1. 每次移動只沿四鄰格移動一格；有效狀態中的蛇節位置互異，且相鄰蛇節相鄰。方向規則禁止立即反向。
2. 若 `nextCell` 命中仍被佔用、且本 tick 不會移除的蛇節，則把「目前蛇頭到 `nextCell` 的新邊」與「既有蛇身中連接該蛇節和目前蛇頭的路徑」合起來，會形成格點圖上的簡單閉合正交迴路。
3. 格點圖上的非退化簡單閉合正交迴路至少有四個轉角；最小情形是矩形。路徑可以有更多轉角，也可以形成凹形輪廓，因此頂點數是至少四個，並沒有四個的上限。
4. 若 `nextCell` 正好是本 tick 不成長時將離開的 tail cell，這是允許的頭尾位置交換，不算自撞；上面的閉合碰撞條件必須排除此例外。

因此，若採用逐頂點／逐線段的幾何碰撞演算法，精確的「目前仍存活的轉角數」可以作為必要條件的 early-out：轉角數不足以形成四頂點閉環時，不必執行較昂貴的幾何掃描；達到門檻後仍必須檢查完整相關路徑，不能因此直接宣告碰撞，也不能只檢查四個固定頂點。

但這個幾何下界不要求本專案採用多邊形演算法。棋盤只有 35 × 27 = 945 格；用 occupancy bitset 檢查 `nextCell` 是 O(1)，比保存／走訪轉角頂點再做線段或多邊形測試更簡單，且不會因頂點數增加而改變成本。故本方案仍以格點佔用集合作唯一碰撞判定依據，不把碰撞送往 GPU，也不把轉角數當成生產版碰撞開關。

目前 `snake.c::game_update()` 的實際行為與問題：

- 先計算下一步 `t_pos`，再檢查牆壁。
- 只有 `turn > 2` 時才走訪鏈結串列。這可以看成原作者試圖利用「閉環至少四個頂點」做必要條件過濾的方向；若 `turn` 精確表示目前路徑上仍存活的實際轉角，這種門檻在幾何上有意義，但它本身不是碰撞測試。
- 現有 `turn` 每收到一次合格的 `WM_KEYUP` 方向事件就加一，而 `is_turn` 只是一個 per-node 布林值。同一個 `WM_TIMER` 移動前若收到多次方向事件，計數可能在同一節上累加，但只留下單一旗標；因此 `turn` 並非可靠的實際頂點數。
- 更關鍵的是，走訪時比較的是 `t_node->pos_x/y` 與**目前的** `head->pos_x/y`，不是候選位置 `t_pos`。它沒有在提交移動前檢查「下一個蛇頭格是否已被佔用」，可能先寫入重疊狀態，再於後續 tick 才發現。
- 蛇節走訪是 O(n)；即使轉角門檻正確，也不會比 bitset 的單次 O(1) 查詢更適合這個固定小棋盤。

**重寫結論：保留「至少四個頂點」作為幾何性質，不保留多邊形頂點法作為正式碰撞實作。** 每個 tick 先算出 `nextCell`，以 occupancy bitset 查詢；若該格已佔用，只在「不成長且該格正是本 tick 將移除的 tail cell」時放行，其餘進入 `GAME_OVER`。不需要額外的 `turn`／頂點計數欄位。轉角資料若日後為轉彎動畫或外觀而保留，必須與碰撞資料分離。

驗證案例至少包含：無法形成閉環的少轉角路徑；最小四頂點矩形閉環；具有六個或更多頂點的凹／折線閉環；下一步命中非 tail 蛇節；不成長時進入 tail cell；成長時命中 tail cell 的拒絕情形。測試須同時核對 occupancy 與 ring buffer 的狀態不變量。

### 2.3 berry 生成的次序錯誤

`spawn_berry()` 只避開當前 `head` 的座標，沒有避開所有蛇身節點，也沒有避開尚未寫回的下一個蛇頭座標。吃到 berry 時，`game_update()` 的順序是：

1. 判斷 `t_pos == berry`。
2. 增加 `snake_len`，呼叫 `spawn_berry()`。
3. 之後才把 `t_pos` 寫入新的 head。

因此，新 berry 可能被放在身體上，甚至放在這一次即將進入的 `t_pos`。這會讓 berry 被蛇身覆蓋，成為不可正常取得的目標。若棋盤已沒有空格，單靠「重抽直到不是 head」也不能保證終止。

重寫後的規則：

- 在移動前先計算 `nextCell`，判定是否吃到 berry。
- 依據是否成長，正確處理尾端格的釋放及碰撞。
- 完成新蛇頭佔用更新後，才生成下一個 berry。
- berry 必須從 **所有未被佔用的格子** 中選取。
- 棋盤已滿時，berry 狀態改成「無 berry／勝利」，不可無限重抽。

對 945 格棋盤，生成 berry 時掃描全部格子成本很低，且容易證明正確。可從隨機起始 index 開始循環掃描，找到第一個空格；若需避免起始位置偏差，可先計算空格數再選第 k 個空格。這是吃果時才執行的 O(945) 工作，不在每個 tick 執行。

### 2.4 蛇身容量與鏈結結構

`snake[200]` 沒有容量檢查。吃到 berry 時直接執行：

```c
head = snake + snake_len;
snake_len++;
```

當 `snake_len == 200` 時，`snake + snake_len` 已指向陣列界外。這不是單純效能問題，而是未定義行為與記憶體破壞。原程式沒有用 heap，因此這不是「沒有 free」造成的 heap leak。

此外，鏈結節點使用指標維護 `next/pre`，而節點實際上又來自同一個固定陣列。這使資料結構比必要的更複雜：要同時維護陣列索引、前後指標、head/tail、長度、轉角旗標。ring buffer 可用固定索引完成相同的頭尾推進，免除指標鏈結不變量。

新容量應直接等於棋盤格數：

```c
enum { BOARD_W = 35, BOARD_H = 27 };
enum { BOARD_CELLS = BOARD_W * BOARD_H }; /* 945 */
```

蛇不可能合法地佔用超過 945 個不同格子，因此這是自然上限，不再猜測「沒有人能達到 200」。

### 2.5 輸入、方向與 turn 計數

目前方向以 `dir_x/dir_y` 的 0、1、2 編碼表示靜止／負方向／正方向，再以位移運算轉成 -1、0、+1。這使方向語意不直觀，而且與轉角計數耦合。

`WM_KEYUP` 中，只要目前某一軸為零，就允許在另一軸上轉向。轉向一旦立即改寫目前方向，下一個鍵盤事件便可能在同一個 timer tick 前再轉一次。這會使蛇在尚未走完一格時連續轉向，也讓 `turn` 與 `is_turn` 的數量不同步。

重寫使用明確 enum：

```c
typedef enum Direction {
    DIR_UP,
    DIR_RIGHT,
    DIR_DOWN,
    DIR_LEFT
} Direction;
```

輸入層只登記一個待執行轉向；每個 simulation tick 最多消耗一個轉向。禁止反方向（例如 RIGHT 時不能直接 LEFT）。不要在 window procedure 內直接修改蛇的位置或執行碰撞。

### 2.6 邊界與座標

現有常數：

- `cellx = 35`、`celly = 27`。
- `max_x = 17`、`max_y = 13`。
- `bound_x = 18`、`bound_y = 14`。
- 蛇的有效座標由牆壁判定可推得為 x = -17..17、y = -13..13。

這組座標目前大致對應 35 × 27 格，但 berry 位置和蛇身位置是以中心為原點的 signed 座標，而視覺化轉換又直接使用浮點縮放。新核心應改用 0-based 格點 `x ∈ [0,34]`、`z ∈ [0,26]`。邊界判定直接檢查整數索引範圍，不使用 `abs()`、`bound_x` 等間接推導。

若要延續舊版比例，初始蛇頭可置於棋盤中心，初始方向向上；但請以測試明確定義初始三節的相鄰關係，不要沿用難以閱讀的正負座標與方向位元編碼。

### 2.7 其他可確認的缺陷／脆弱點

- `game_init()` 沒有重設 `pause`。目前按鍵流程使它不容易在既有操作下觸發，但初始化函式應明確重設所有遊戲狀態。
- `spawn_berry()` 沒有確保 berry 不在蛇身上，且未處理棋盤已滿。
- `rand()` 未呼叫 `srand()`，不同執行工作階段可能得到相同序列。這不影響碰撞正確性，但應決定是否要可重現 seed。
- `abs`、`rand`、`RAND_MAX` 應明確包含 `<stdlib.h>`；不能依賴其他標頭的間接宣告。
- `inline` 在不同 C 語言標準／GCC inline linkage 語意下容易造成困惑。重寫先用 `static` 小函式，是否 inline 交給最佳化器。
- `register` 提示在現代 GCC 最佳化下沒有可依賴的效能保證；重寫時移除，交由 compiler optimizer 決定暫存器配置。
- 舊版以 `printf` 報錯，但 `-mwindows` GUI 子系統沒有一般 console 視窗，錯誤可能看不到。應改用 `OutputDebugStringW`、log 檔或必要時 `MessageBoxW`。
- `WM_PAINT` 只做 BeginPaint/EndPaint，沒有真正重繪場景；暴露、恢復視窗、遊戲結束等狀態不保證顯示正確。
- 沒有處理 window resize / viewport 更新。新版本即使初期固定視窗，也應正確處理 `WM_SIZE` 和最小化。
- `wglCreateContext`、`wglMakeCurrent` 未完整檢查失敗。建立視窗、取得 DC、設定 pixel format、建立 context 的中途錯誤也直接 return，沒有統一清理路徑。
- 正常結束時，訊息迴圈通常是在 `WM_DESTROY` 後收到 WM_QUIT；此時才呼叫 `ReleaseDC(hWnd, hDC)` 和 `DestroyWindow(hWnd)`，生命週期順序不理想。重寫應在 HWND 尚有效時釋放 renderer／DC，再銷毀視窗。
- 沒有明確的 `glClearColor`、完整的 repaint 流程或 resize 流程。D3D11 版應明確建立 render target、depth buffer、viewport、clear 與 Present。

### 2.8 關於「避免 malloc」的判斷

避免每個 tick 配置／釋放記憶體是合理的，但不能以指標鏈結或固定 200 節陣列取代完整容量與狀態管理。此遊戲的棋盤大小已知，最簡單且可靠的做法是：

- 遊戲核心：靜態固定大小陣列、索引與 bitset。
- Renderer：建立一次固定容量 GPU instance buffer；只有 `render_revision` 改變時才以一次 WRITE_DISCARD Map/Unmap 更新完整 instance batch；重繪相同畫面時重用既有 instance data。
- D3D11 COM 物件：只在 renderer 初始化、resize、shutdown 建立／釋放；不得每一節蛇身每一幀建立 COM object。
- 不使用每 tick `malloc/free`，也不必使用全域指標鏈結串列。

## 3. 目標架構與檔案配置

建議在重寫時逐步收斂到以下結構；不必第一個 commit 就把所有檔案一次搬完。

```text
GL_snack/
├── README.md
├── TRAN_D3D11_1.md
├── Makefile
├── include/
│   ├── game.h
│   ├── renderer_d3d11.h
│   └── math3d.h
├── src/
│   ├── main_win32.c
│   ├── game.c
│   ├── renderer_d3d11.c
│   └── math3d.c
├── shaders/
│   └── snake.hlsl
└── tests/
    └── test_game.c
```

模組責任：

| 模組 | 唯一責任 | 不應依賴 |
|---|---|---|
| `main_win32.c` | 建立 HWND、訊息迴圈、輸入、時鐘、生命週期 | 遊戲資料結構內部細節 |
| `game.c/.h` | 格點規則、方向、碰撞、成長、berry、勝負 | Windows、D3D、DXGI、OpenGL |
| `renderer_d3d11.c/.h` | device、swap chain、resource、pipeline、draw | 遊戲規則的修改 |
| `math3d.c/.h` | 4×4 matrix 與向量運算 | Win32、遊戲狀態 |
| `test_game.c` | 不建立視窗、不啟動 D3D 的遊戲核心測試 | Renderer |

`GameState` 是 renderer 的唯讀輸入；renderer 不得以「畫面上的位置」反推遊戲碰撞或蛇身狀態。

### 3.1 檔案責任及依賴方向

保持四個主要模組，不增加 entity/component system、resource manager framework 或通用 renderer abstraction：

| 檔案 | 公開責任 | 依賴方向 |
|---|---|---|
| `include/game.h`、`src/game.c` | 格點、蛇身 ring buffer、occupancy、碰撞、berry、方向及勝負 | 純 C；不得 include Windows、D3D11、DXGI |
| `include/renderer_d3d11.h`、`src/renderer_d3d11.c` | D3D device、swap chain、固定 GPU resources、instance upload、draw、Present | 可讀取 `GameState`，不得修改遊戲狀態 |
| `include/math3d.h`、`src/math3d.c` | Vec3、Mat4、view/projection、矩陣乘法 | 不依賴 Win32 或遊戲規則 |
| `src/main_win32.c` | HWND、訊息、QPC、輸入轉交、啟停與模組生命週期 | 呼叫 Game 與 Renderer 公開介面，不直接操作 D3D resource |

`GameState` 是唯一遊戲狀態來源；`Renderer` 是 GPU resource 的唯一 owner。Win32 host 只協調兩者，不複製一份蛇身或 berry 狀態。不得讓 renderer 依畫面 pixel、depth buffer 或 instance buffer 反推碰撞。

### 3.2 自訂函式的命名與介面契約

以下是實作者應手寫的函式介面規格，不是已實作程式。函式名稱在四個模組內固定使用小寫 snake_case；模組外只呼叫標示為 Public 的函式。所有可能失敗的 D3D 建立／resize／render 函式回傳原始 `HRESULT`，不可只回傳不含原因的 bool。

| 函式 | 可見性 | 參數／回傳 | 唯一責任及不變量 |
|---|---|---|---|
| `game_init` | Public | `void (GameState *g, uint32_t seed)` | 僅對未初始化的 GameState 使用；設定所有欄位、初始三節、occupancy、方向、分數、berry 與 PRNG；設定 `render_revision=1`；不得配置 heap |
| `game_reset` | Public | `void (GameState *g, uint32_t seed)` | 只對已初始化 GameState 使用；先保存 revision，再重設所有遊戲欄位，最後以舊 revision 呼叫 `game_mark_render_changed` 一次，使 Renderer 必定重新上傳新的初始 instance list |
| `game_queue_direction` | Public | `bool (GameState *g, Direction d)` | 驗證 enum、反方向限制及單一 pending slot；成功只記錄輸入，不移動蛇 |
| `game_step` | Public | `void (GameState *g)` | 一次且僅一次 simulation tick；依 4.3 的固定順序完成或拒絕移動 |
| `game_snake_cell_at` | Public | `bool (const GameState *g, uint16_t from_head, Cell *out)` | 以 0 表示 head、length-1 表示 tail；越界回傳 false，不修改 state |
| `game_validate_invariants` | Test/Debug | `bool (const GameState *g)` | 全量核對 ring buffer、occupancy、相鄰性、berry、長度及 render_revision 非零；Release 不必每 tick 呼叫 |
| `game_cell_in_bounds` | Private | `bool (Cell c)` | 檢查 0≤x<35、0≤z<27 |
| `game_cell_index` | Private | `uint16_t (Cell c)` | 僅對已驗證格點回傳 z*35+x |
| `game_occupancy_test` | Private | `bool (const GameState *g, Cell c)` | 對已驗證 Cell 回傳 bit 狀態，不修改 g |
| `game_occupancy_set` | Private | `void (GameState *g, Cell c)` | 設定對應 bit；只在 c 已通過 bounds check 後呼叫 |
| `game_occupancy_clear` | Private | `void (GameState *g, Cell c)` | 清除對應 bit；呼叫前必須證明該格正被佔用 |
| `game_rng_next` | Private | `uint32_t (GameState *g)` | 使用 xorshift32：依序執行 `x ^= x << 13`、`x ^= x >> 17`、`x ^= x << 5`，將結果寫回 `rng_state` 並回傳；state 不可為 0 |
| `game_rng_bounded` | Private | `uint32_t (GameState *g, uint32_t bound)` | `bound>0`；以 `threshold = (uint32_t)(-bound) % bound` rejection sampling，重抽直到 `r >= threshold`，再回傳 `r % bound`；不可直接使用有 modulo bias 的 `rand()%bound` |
| `game_mark_render_changed` | Private | `void (GameState *g)` | 將 `render_revision` 遞增一次並跳過 0；只由 game_step 或 game_reset 在完成 instance-list 變更後呼叫；game_init 直接設定為 1 |
| `game_spawn_berry` | Private | `bool (GameState *g)` | 只在空格中選 berry；無空格回傳 false，由 caller 設 `GAME_WON`；不自行遞增 render_revision，由完成本 tick 的 caller 統一遞增 |
| `renderer_init` | Public | `HRESULT (Renderer *r, HWND hwnd, UINT width, UINT height, bool require_11_1)` | 建立 device、swap chain、size resources、fixed pipeline 與 buffers；失敗保留可安全 shutdown 的狀態 |
| `renderer_resize` | Public | `HRESULT (Renderer *r, UINT width, UINT height)` | 只重建 back buffer RTV、depth texture/DSV 與 viewport/projection；0 尺寸回報 S_FALSE 或由 host 暫停呼叫 |
| `renderer_render` | Public | `HRESULT (Renderer *r, const GameState *g)` | revision 改變時重建／upload CPU instance stream；每個有效 frame 均 draw、Present |
| `renderer_shutdown` | Public | `void (Renderer *r)` | 可重複呼叫；解除 context references，按 owner 關係 Release 所有 COM object，指標清 NULL |
| `renderer_create_device` | Private | `HRESULT (Renderer *r, bool require_11_1)` | 建立 hardware device 並記錄實際 feature level/adapter；依 6.2 僅在 E_INVALIDARG 情況重試 |
| `renderer_create_swap_chain` | Private | `HRESULT (Renderer *r, HWND hwnd)` | 建立 HWND flip-model swap chain |
| `renderer_create_size_resources` | Private | `HRESULT (Renderer *r, UINT width, UINT height)` | 建立 RTV、depth texture、DSV 及 viewport |
| `renderer_create_pipeline` | Private | `HRESULT (Renderer *r)` | 建立 shaders、input layouts、rasterizer/depth states 及 constant buffer |
| `renderer_create_geometry` | Private | `HRESULT (Renderer *r)` | 建立不可變 board/cube VB/IB 及固定容量 dynamic instance VB |
| `renderer_build_instances` | Private | `bool (Renderer *r, const GameState *g)` | 僅在 render_revision 變更或 upload invalid 時，按 head→tail 順序重建 CPU instance array；不得變更 GameState |
| `renderer_upload_instances` | Private | `HRESULT (Renderer *r)` | 僅在版本變更或 upload invalid 時 WRITE_DISCARD Map、連續 copy、Unmap；成功後記錄 uploaded_render_revision；不需要更新時不呼叫 |
| `app_init` | Public to WinMain | `bool (App *a, HINSTANCE instance, int show_cmd)` | 註冊 class、建立 HWND、初始化 Game/Renderer；失敗時呼叫 app_shutdown |
| `app_run` | Public to WinMain | `int (App *a)` | 執行 message/QPC loop；WM_QUIT 後回傳 exit code |
| `app_shutdown` | Public to WinMain | `void (App *a)` | 停止 loop、renderer_shutdown、釋放 DC、DestroyWindow、UnregisterClass；可重複呼叫 |
| `window_proc` | Private callback | Win32 WndProc signature | 只處理訊息、更新 flags、轉交方向命令；不在 callback 中執行 game_step 或 GPU draw |

PRNG 初始化與 berry 選擇：

- `seed==0` 時替換成固定非零常數 `0x6D2B79F5`，避免 xorshift32 的全零吸收狀態。
- 每次 PRNG 更新都使用 32-bit unsigned wraparound；不可對 signed integer 做 overflow。
- `game_spawn_berry` 先計算空格總數 `empty_count`；若為 0 回傳 false；否則使用 `game_rng_bounded(g, empty_count)` 選第 k 個空格，再從 board index 0..944 掃描並選出第 k 個未佔用格。這使每個空格被選到的機率相同，最多掃描 945 格，只在生成 berry 時執行。



Public 函式的前置條件、後置條件與失敗路徑，必須在 header 註解及測試中一致。

`App` 僅定義於 `main_win32.c`，不放入 `game.h` 或 `renderer_d3d11.h`。至少保存：`HINSTANCE`、`HWND`、`HDC`、window-class registered flag、`GameState`、`Renderer`、QPC frequency/last counter/accumulator、running/minimized/renderer-initialized flags，以及退出碼。App 不擁有 Renderer 內部 COM pointer；它只呼叫 Renderer 公開介面。Renderer 不擁有 HWND/HDC；只在 init 收到 HWND 並在 swap chain 建立時使用。

`App` 的欄位規格（定義在 `main_win32.c`，不是 public header）：

```c
typedef struct App {
    HINSTANCE instance;
    HWND hwnd;
    HDC hdc;
    ATOM window_class_atom;
    GameState game;
    Renderer renderer;
    LARGE_INTEGER qpc_frequency;
    LARGE_INTEGER qpc_previous;
    uint64_t accumulator_qpc_ticks;
    UINT pending_width;
    UINT pending_height;
    int exit_code;
    bool running;
    bool minimized;
    bool resize_pending;
    bool redraw_pending;
    bool close_requested;
    bool renderer_initialized;
} App;
```

Window class name 和 title 使用固定 UTF-16 string constant，不需要在 App 重複保存兩份可變字串。Window procedure 透過 `WM_NCCREATE` 的 `CREATESTRUCTW::lpCreateParams` 將 App pointer 設入 `GWLP_USERDATA`；後續訊息由 `GetWindowLongPtrW` 取回。不得從全域變數猜測目前 App instance。



Private 函式不可直接被 Win32 host 呼叫。不要為單一遊戲增加通用 allocator、job system、scene graph、ECS 或 resource cache。

### 3.2.1 Header include 與 C COM 巨集次序

- `game.h`：只 include `<stdbool.h>`、`<stdint.h>`；不 include Windows/D3D headers。
- `math3d.h`：只 include `<stdbool.h>`。
- `renderer_d3d11.h`：先定義 `COBJMACROS`，再 include `<windows.h>`、`<d3d11_1.h>`、`<dxgi1_2.h>`、`<stdint.h>`、`<stdbool.h>`，最後 include `game.h` 和 `math3d.h`。此 header 定義 `CubeKind`、`CubeInstance`、`CubeVertex`、`BoardVertex`、`SceneConstants`、`Renderer`。
- `main_win32.c` include `<windows.h>`、`<profileapi.h>`、`<stdint.h>`、`<stdbool.h>`、`game.h`、`renderer_d3d11.h`。不得 include HLSL source 作為 C header。
- `d3dcompiler.h` 只由 `renderer_d3d11.c` include；runtime shader compile 在 Renderer 中執行，不讓 Game module 依賴 D3D compiler。

### 3.3 Math3d 型別與函式契約

`math3d.h` 僅定義小型向量／矩陣操作，不引入通用 math library 或 SIMD abstraction：

```c
typedef struct Vec3 {
    float x, y, z;
} Vec3;

typedef struct Mat4 {
    float m[16];
} Mat4;

Vec3 math3d_add(Vec3 a, Vec3 b);
Vec3 math3d_sub(Vec3 a, Vec3 b);
float math3d_dot(Vec3 a, Vec3 b);
Vec3 math3d_cross(Vec3 a, Vec3 b);
bool math3d_normalize(Vec3 v, Vec3 *out);
Mat4 math3d_identity(void);
Mat4 math3d_mul(Mat4 a, Mat4 b);
bool math3d_look_at_lh(Vec3 eye, Vec3 target, Vec3 up, Mat4 *out);
bool math3d_ortho_lh(float width, float height,
                     float near_z, float far_z, Mat4 *out);
```

矩陣 convention 固定如下，避免 CPU/HLSL 各自轉置：

- `Mat4.m` 以 row-major 儲存；translation components 位於第 4 row（陣列 index 12、13、14）。
- 使用 row vector：`clip = position * view * projection`；`math3d_mul(a,b)` 回傳一般矩陣乘積 `a*b`，故 view-projection = `math3d_mul(view, projection)`。
- HLSL constant buffer 宣告 `row_major float4x4 view_proj`，Vertex Shader 使用 `mul(float4(position,1), view_proj)`；不得在上傳前再轉置一次。
- `math3d_look_at_lh` 使用 Direct3D left-handed view convention；`math3d_ortho_lh` 使用 left-handed depth range [0,1]。兩者對零長度 look direction、up 與 forward 平行、width/height 非正、near/far 不合法時回傳 false，不產生 NaN matrix。
- `math3d_normalize` 遇到接近零向量回傳 false；呼叫者必須處理，不可默默除以零。
- Cube 不旋轉、不做 non-uniform scaling；法線直接使用 mesh normal。不得為此場景加入 general inverse-transpose matrix。

## 4. 遊戲核心重寫規格

### 4.1 棋盤與固定容量

```c
enum {
    BOARD_W = 35,
    BOARD_H = 27,
    BOARD_CELLS = BOARD_W * BOARD_H,
    OCC_WORD_BITS = 64,
    OCC_WORDS = (BOARD_CELLS + OCC_WORD_BITS - 1) / OCC_WORD_BITS
};

typedef struct Cell {
    int16_t x;
    int16_t z;
} Cell;

typedef struct Snake {
    Cell segments[BOARD_CELLS];
    uint16_t head_slot;
    uint16_t length;
} Snake;
```

`head_slot` 指向目前蛇頭；其餘蛇節沿 ring buffer 的反方向排列。下一個 head slot 為：

```c
next_head = (head_slot + 1) % BOARD_CELLS;
```

尾端 slot 在寫入新 head 前由目前長度推得：

```c
tail_slot = (head_slot + BOARD_CELLS - length + 1) % BOARD_CELLS;
```

請把 ring buffer 的方向、索引語意寫在 `game.h` 註解和測試中；不要在不同函式各自重算出另一套定義。索引運算應使用足夠寬的 unsigned integer，先避免負數再轉成索引。

格點到 bitset index：

```c
cell_index = (uint32_t)cell.z * BOARD_W + (uint32_t)cell.x;
word_index = cell_index / 64;
bit_mask   = UINT64_C(1) << (cell_index % 64);
```

occupancy bitset 的設置／清除／測試都包成三個小函式，例如 `occupancy_set`、`occupancy_clear`、`occupancy_test`。先檢查 `x/z` 範圍，絕不可讓負值進入 unsigned index。

### 4.2 GameState

建議至少有：

```c
typedef enum Direction {
    DIR_UP,
    DIR_RIGHT,
    DIR_DOWN,
    DIR_LEFT
} Direction;

typedef enum GameStatus {
    GAME_RUNNING,
    GAME_PAUSED,
    GAME_OVER,
    GAME_WON
} GameStatus;

typedef struct GameState {
    Snake snake;
    uint64_t occupied[OCC_WORDS];
    Cell berry;
    Direction direction;
    Direction pending_direction;
    uint8_t has_pending_direction;
    GameStatus status;
    uint32_t score;
    uint32_t tick_ms;
    uint32_t rng_state;
    uint64_t render_revision;
    uint8_t has_berry;
} GameState;
```

這是 `GameState` 的規範 layout；除非同步更新所有 ABI、函式契約與測試，否則不得任意改變欄位型別或語意。每個欄位在 `game_init`／`game_reset` 都必須明確設定。

`render_revision` 是 instance list 的版本號，初次 game_init 設為非零值 1；game_reset 不歸零，而是重設蛇身／berry 後遞增既有版本。 `game_reset` 必須先把舊 `render_revision` 保存到暫存值，再重設其他 GameState 欄位，最後恢復該版本並呼叫一次 `game_mark_render_changed`；不可先 `memset(g,0,sizeof(*g))` 再從 1 開始，否則可能與 Renderer 已上傳版本相同。只有蛇節位置／長度或 berry 的存在／位置改變時才遞增；單純改方向 pending、暫停狀態或 tick counter 不遞增。每個成功提交的移動 tick 最多遞增一次，並涵蓋該 tick 內的 berry 更新。若日後新增會改變畫面內容的 GAME_OVER/GAME_WON overlay，該視覺狀態變更也必須遞增。Renderer 只比較版本號，不讀取或修改此欄位。使用 uint64_t；0 保留為「未初始化」標記，遞增溢位後跳過 0。

若隨機數 seed 需要重現測試，請把 PRNG state 放在 GameState 內，使用簡單、明確、固定寬度的 PRNG；不要讓測試依賴 C runtime 的全域 `rand()` 狀態。

### 4.3 每個 tick 的唯一更新順序

`game_step(GameState *g)` 應採以下順序：

1. 若狀態不是 `GAME_RUNNING`，不移動。
2. 若存在合法 pending direction，套用一次，清除 pending flag。
3. 由目前 head 與 direction 計算 `nextCell`。
4. 若 `nextCell` 超出棋盤，進入 `GAME_OVER`，不改動蛇身。
5. 計算 `willGrow = has_berry && nextCell == berry`。
6. 計算目前 tail cell。
7. 若 `nextCell` 已佔用，只有在 **不成長且 nextCell 正好等於本 tick 會移除的 tail cell** 時才允許；其餘均為自撞。
8. 若不成長，清除舊 tail 的 occupancy bit。
9. 推進 ring buffer head slot，寫入 nextCell，並設置該格 occupancy bit。
10. 若成長，增加 length 與 score；再從目前所有空格生成 berry。若沒有空格，設 `GAME_WON` 並令 `has_berry = 0`。
11. 本 tick 已完成蛇節／berry 的所有 instance-list 變更後，若可見資料確實改變，呼叫一次 `game_mark_render_changed(g)`；若碰撞而未移動、暫停或只有 pending direction 改變，則不遞增。
12. 最後檢查狀態不變量（至少在 Debug／測試版本）。

重要邊界情況：

- **不成長、nextCell 等於 tail：允許。** 因為同一個 tick 會先移除尾節，蛇頭進入尾節原來的位置是合法的。
- **成長、nextCell 等於 tail：不允許。** 成長不會移除 tail，目標格仍被佔用。
- 新 berry 一定在蛇頭寫入後才生成，而且一定不在任何蛇節位置。
- 邊界碰撞在任何 ring buffer 或 occupancy 修改之前完成；死亡時不留下半更新狀態。
- 若 board full，不再嘗試產生 berry，不得進入無限迴圈。

頂點下界不改變這個更新順序：自撞必須在任何 ring buffer／occupancy 修改前，以 `nextCell` 查詢完成。幾何測試若只為研究或 Debug cross-check 而保留，結果必須與 occupancy 判定一致；不能用頂點數門檻略過正式 bitset 查詢。


### 4.4 occupancy 不變量

每個有效 tick 完成後，以下條件必須成立：

1. `0 < snake.length <= BOARD_CELLS`（除非明確定義空蛇狀態）。
2. occupancy set bit 數等於 `snake.length`。
3. 蛇的所有節點都在棋盤內，且沒有兩節佔用同一格。
4. 相鄰蛇節的 Manhattan distance 恆為 1。
5. head slot 指向目前頭部；tail slot 公式指向最末端。
6. `has_berry` 為真時，berry 在棋盤內且 occupancy 為 false。
7. 成長時長度恰好增加 1；普通移動時長度不變。

上述條件可在 Debug 測試中掃描整條蛇驗證。Release build 可移除昂貴的全盤 invariant scan，但不可移除實際碰撞與索引邊界檢查。

### 4.5 方向輸入

方向判斷以 enum 和明確的 opposite 函式實作：

- RIGHT 不能直接變 LEFT；LEFT 不能直接變 RIGHT。
- UP 不能直接變 DOWN；DOWN 不能直接變 UP。
- 一個移動 tick 最多使用一個轉向。
- 多次 key event 不得在同一個 tick 導致連續兩次轉向。
- 暫停、GAME_OVER、GAME_WON 時，方向輸入不得改變蛇身。
- restart 必須呼叫 `game_reset`，重新初始化 direction、pending direction、status、score、length、occupancy、berry 及計時資料；不可對既有 GameState 再呼叫 `game_init`，以免 render_revision 重設並與 Renderer 已上傳版本相同。

不要再使用 `dir_x/dir_y` 的 0/1/2 位元編碼。

### 4.6 遊戲核心函式契約與索引語意

`game.h` 只公開 `Cell`、`Direction`、`GameStatus`、`Snake`、`GameState` 及 3.2 的 Public 函式。occupancy helpers、PRNG helpers、berry selection helper 留在 `game.c` 的 file scope。

Ring buffer 唯一索引定義：

- `head_slot` 永遠指向目前蛇頭。
- 從 head 往 tail 讀取第 k 節，slot 是 `(head_slot + BOARD_CELLS - k) % BOARD_CELLS`，其中 `0 <= k < length`。
- `tail_slot = (head_slot + BOARD_CELLS - length + 1) % BOARD_CELLS`。
- 推進新 head 前，普通移動可回收的 tail slot 是上述 tail_slot；成長時不得先回收 tail。
- `game_snake_cell_at(g,k,out)` 必須採同一方向定義，Renderer 不可自行複製另一套 ring arithmetic。

Occupancy bitset：

- `BOARD_CELLS=945`，word count = ceil(945/64)=15。
- `word = index >> 6`；`bit = index & 63`；mask 使用 `UINT64_C(1) << bit`。
- 最後一個 word 只有 49 個有效 bit；其餘 15 個高 bit 必須維持 0。
- `game_cell_index` 的參數必須先通過 bounds check，不能把負數 Cell cast 成 unsigned 後再計算 index。

`game_step` 的錯誤原子性：

- 牆外或自撞時只改 `status`，不得部分推進 ring buffer 或 occupancy。
- 不成長且 `nextCell == tailCell` 時，先解除 tail 的 bit，再寫入新 head；這是唯一允許進入已佔用格的例外。
- 成長時不清 tail bit；因此命中 tail 格仍是自撞。
- 新 berry 只能在完成新 head occupancy 後生成；沒有空格時 `has_berry=0` 且 `status=GAME_WON`。
- `game_queue_direction` 在已有 pending direction 時採「第一個合法輸入優先」；後續 key event 不覆寫本 tick 的 pending value。若實作選擇「最後一個合法輸入優先」，必須改測試及本文規格，不能兩者混用。

Renderer 對 `GameState` 只透過 const pointer 讀取；讀取每節時呼叫 `game_snake_cell_at`，或在 renderer 內使用已明確複製的相同索引公式，但不可寫回 ring buffer。

## 5. Win32 訊息與固定步長時鐘

### 5.1 模擬與渲染時鐘分離

舊版把 `WM_TIMER` 當成每一個遊戲步驟；Timer 訊息會受到 Windows 訊息排程及系統解析度影響，不應將「每次收到 WM_TIMER」視為精確經過一個固定時間間隔。

建議以 `QueryPerformanceCounter` 取得單調高解析度時間，使用 accumulator 執行固定步長模擬：

- `tick_ms` 是目前遊戲速度。
- elapsed time 加入 accumulator。
- accumulator 足夠一個 tick 時呼叫一次 `game_step()`，並扣除一個 tick。
- 一次訊息延遲不可讓 accumulator 無限制追趕；應設定最大 catch-up 次數或 elapsed clamp。
- Render 可在每次迴圈／需要 repaint 時執行，不得讓 FPS 直接決定蛇的移動速度。
- 暫停時清理 accumulator 或重設時間基準，避免解除暫停後一次追趕大量 tick。

使用 `MsgWaitForMultipleObjectsEx`、waitable timer 或合理的訊息等待策略避免空轉。不要用無限 `PeekMessage` + 無等待迴圈導致 CPU 長期滿載。

### 5.2 Win32 window procedure

Window procedure 只做短操作，不直接呼叫 renderer draw、Map/Unmap、resize 或 COM Release：

- `WM_KEYDOWN/WM_KEYUP`：把按鍵轉成遊戲命令，呼叫或排入 `game_queue_direction`；不在此處移動蛇。Restart key 只設置 restart-request flag，由 `app_run` 在 callback 返回後呼叫 `game_reset`。
- `WM_SIZE`：只記錄 pending width/height 及 minimized flag。訊息處理返回後，由 `app_run` 消耗 resize flag，再呼叫 `renderer_resize`。
- `WM_PAINT`：只執行 `BeginPaint`/`EndPaint` 並設定 `needs_redraw`；實際 `renderer_render` 由 `app_run` 執行，不在 callback 內 draw。
- `WM_ERASEBKGND`：D3D renderer 接管整個 client area 時可抑制多餘 GDI 背景擦除，但必須確保第一次 render 會清除 RTV。
- `WM_CLOSE`：只設定 close-request flag／通知主迴圈結束；主迴圈退出後由 `app_shutdown` 依序關閉 renderer、釋放 HDC、DestroyWindow、UnregisterClass。
- `WM_DESTROY`：只呼叫 `PostQuitMessage`；不得把正常 COM/HDC cleanup 延到 HWND 已銷毀之後。

`app_run` 的 loop 順序：先完整排空待處理 Win32 messages；若收到 WM_QUIT，退出 loop；處理 pending resize（非最小化才呼叫 `renderer_resize`）；讀取 QPC 並執行受 catch-up 上限約束的固定 `game_step`；最後在需要 redraw 且視窗非最小化時呼叫 `renderer_render`。等待訊息／timer 的動作放在 loop 尾端，不以空轉 `PeekMessage` 取代等待。

建議有一個明確的 `app_shutdown`，且可重複呼叫而不重複釋放。錯誤退出路徑與正常退出路徑都走同一個 cleanup。

## 6. D3D11.1 裝置與 swap chain

### 6.1 Feature Level 11_1 與 ID3D11Device1 不可混為一談

Feature Level 表示 GPU 支援的功能集合；`ID3D11Device1` 是 D3D11.1 runtime 提供的介面版本。兩者相關，但不是同一個欄位。

- `D3D11CreateDevice` 回傳建立的 `ID3D11Device`、immediate context 與實際取得的 `D3D_FEATURE_LEVEL`。
- 如果程式要呼叫 D3D11.1 新增介面，還要對 device/context 分別 QueryInterface 取得 `ID3D11Device1`、`ID3D11DeviceContext1`，並檢查 HRESULT。
- 本遊戲的基本 cube instancing、vertex/index buffer、depth buffer、基本 shader 與 draw call 可用 D3D11 pipeline 完成；不要為了「使用 11_1」而加入不需要的 11.1 專屬功能。

### 6.2 Device 建立與 E_INVALIDARG 重試

明確把 Feature Level 11_1 放在候選清單第一位。重要限制：若機器沒有 D3D11.1 runtime，候選清單包含 `D3D_FEATURE_LEVEL_11_1` 時，`D3D11CreateDevice` 可能直接回傳 `E_INVALIDARG`，而不是自動略過 11_1 再建立 11_0。因此要有一次明確的重試：

```c
static const D3D_FEATURE_LEVEL levels_11_1[] = {
    D3D_FEATURE_LEVEL_11_1,
    D3D_FEATURE_LEVEL_11_0
};

static const D3D_FEATURE_LEVEL levels_11_0[] = {
    D3D_FEATURE_LEVEL_11_0
};

/* 先以 levels_11_1 建立。
   若 hr == E_INVALIDARG，再以 levels_11_0 重試。
   最後必須檢查實際回傳的 featureLevel。 */
```

建議政策：

- 預設設定要求實際回傳 `D3D_FEATURE_LEVEL_11_1`；未達標就顯示清楚錯誤並退出。
- 只有明確開啟相容模式時，才接受 11_0；啟動時記錄實際 level。
- 不能把所有 HRESULT 失敗都當成 `E_INVALIDARG` 重試；只在文件指定的相容性情況執行該重試。
- 初期先用 hardware driver；可額外提供 WARP 軟體裝置作診斷或測試 fallback，但不能把 WARP 成功記成硬體 FL11_1。
- 若設定非 NULL adapter，driver type 必須是 `D3D_DRIVER_TYPE_UNKNOWN`；使用預設 adapter（NULL）才搭配 `D3D_DRIVER_TYPE_HARDWARE`。

D3D11.1 的完整功能以 Windows 8 起為主；Windows 7 Platform Update 提供的是部分支援，不能把它當作本專案 FL11_1 的通用保證。乾淨部署先以 Windows 10/11 x64 為基準。

### 6.3 Swap chain

對 Windows 10/11 目標，建議：

- 先建立 D3D11 device/context，再從 device 取得 DXGI device、adapter、factory。
- 使用 `IDXGIFactory2::CreateSwapChainForHwnd`。
- 使用雙 buffer（至少兩個），`DXGI_FORMAT_R8G8B8A8_UNORM`，sample count 1。
- 使用 flip model；Windows 10/11 可選 `DXGI_SWAP_EFFECT_FLIP_DISCARD`。若把支援範圍擴到 Windows 8，應依平台改用受支援的 flip effect，而非假定所有系統都有 FLIP_DISCARD。
- 每幀 render 完成後呼叫 `Present(1, 0)` 作為初始 vsync 設定；若未來需要獨立調校再處理 tearing / sync interval。
- Flip-model Present 後，依 DXGI flip-model 規則重新綁定 back buffer RTV，再開始下一次 render；不要假設 Present 後 back buffer 仍保持原本的 OM binding。

D3D11.1 文件已建議 HWND desktop app 使用 `CreateSwapChainForHwnd` 一類的新 API，而不是沿用舊 `IDXGIFactory::CreateSwapChain`。

### 6.4 Render target、depth buffer 與 resize

初始化順序：

1. Device、immediate context。
2. Swap chain。
3. 取得 swap chain back buffer。
4. 由 back buffer 建立 RTV。
5. 建立 depth texture（例如 `DXGI_FORMAT_D24_UNORM_S8_UINT`）與 DSV。
6. 綁定 RTV/DSV，設定 viewport。
7. 建立 pipeline state、shader、mesh buffer、instance buffer、constant buffer。

處理 `WM_SIZE`：

1. 若 width 或 height 為 0（最小化），暫停 resize／render。
2. 呼叫 `OMSetRenderTargets(0,NULL,NULL)` 解除 RTV/DSV binding。
3. Release 舊 RTV、DSV、depth texture，以及所有持有 back buffer 的 reference；若之前將 back-buffer resource 另外取得並保留，該 reference 也必須 Release。
4. 呼叫 `ResizeBuffers`。正常 resize 不呼叫 `ClearState()`，以免清除與 back buffer 無關的固定 pipeline bindings。
5. 重新取得 back buffer、建立 RTV、depth texture、DSV。
6. 更新 viewport 和 projection aspect ratio。
7. 恢復 render target binding。

`ResizeBuffers` 前必須解除 context 對 back buffer 的 binding，並釋放 back buffer 的直接與間接 reference；只 Release RTV 而仍把它綁在 context 上，仍可能 resize 失敗。`GetBuffer` 的暫時 reference 也應在建立 RTV 後立即 Release。每一步檢查 HRESULT。

### 6.5 D3D11 resource 配置策略與 CPU→GPU 更新路徑

本遊戲每幀只有一個 cube mesh、一個最多 945 筆的 instance stream，以及少量 camera／lighting constants。優化目標是固定資源生命週期、減少每幀更新與避免 CPU/GPU 同步，而不是使用所有 D3D11.1 新功能。

| Resource | Usage / CPU access | 建立與更新政策 |
|---|---|---|
| Cube vertex/index buffer | IMMUTABLE / 無 | 初始化建立一次；每幀不更新 |
| Board/grid geometry | IMMUTABLE / 無 | 靜態幾何一次提交；不逐格建立 resource |
| Instance buffer | DYNAMIC / CPU_ACCESS_WRITE | 固定容量 945；只在 instance-list `render_revision` 改變時 Map 一次、WRITE_DISCARD、寫完整 stream、Unmap 一次 |
| Camera/scene constant buffer | DEFAULT 或 DYNAMIC | 只在 camera、resize 或場景常數變動時更新；以量測比較 UpdateSubresource 與 WRITE_DISCARD |
| Back buffer | Swap chain 管理 | resize 時重建 view |
| Depth texture/DSV | DEFAULT / 無 | resize 時重建；不作 CPU readback |

Instance stream 的主要路徑：

1. 僅在 `render_revision` 改變或 upload-valid flag 為 false 時，從 GameState ring buffer 順序輸出蛇節，再附加 berry（若存在）。
2. instance count = snake.length + (has_berry ? 1 : 0)，必須 <= BOARD_CELLS。
3. 需要更新時以 D3D11_MAP_WRITE_DISCARD 一次 Map，寫完整有效 instance list 後 Unmap；版本相同時不執行 Map/Unmap，直接重用 instance VB 原有資料。
4. Map 期間不呼叫 Draw、Present、GetData 或其他 immediate-context command。
5. 只有 build/Map/copy/Unmap 全部成功後才更新 uploaded revision；Map 失敗或 count 越界時，不得以舊版資料代表新 GameState 繼續繪製。

WRITE_DISCARD 使舊內容可視為 undefined；runtime/driver 可以透過 resource renaming 避免覆寫 GPU 尚在使用的舊資料，但應用程式不可依賴特定 renaming 實作，也不可宣稱每次 Map 都零等待。對本遊戲，一次 discard 寫完所有 instances 比自行管理多段 append ring 更容易驗證，亦避免不必要的 query/fence 回收邏輯。

D3D11.1 NO_OVERWRITE 的使用邊界：

- D3D11_MAP_WRITE_NO_OVERWRITE 的契約是應用程式不得覆寫 GPU 仍可能讀取的區域；它不是更快的 WRITE_DISCARD。
- Dynamic vertex/index buffer 的 NO_OVERWRITE 原本就是 D3D11 的更新模式；D3D11.1 額外擴展至 dynamic constant buffer 與 dynamic-buffer SRV，這兩種新增用途須查 D3D11_FEATURE_DATA_D3D11_OPTIONS 相應欄位。不可把擴展能力套用到其他 resource type 或 bind flag。
- 本遊戲每幀只有一個連續 instance batch，沒有多個 producer 逐段 append 的需求；第一版不使用 NO_OVERWRITE，也不建立 query ring 追蹤 instance buffer 子區段。
- 只有未來出現多個不相鄰 batch，且 profiler 顯示 WRITE_DISCARD/Map 成為可重現瓶頸時，才設計 append allocator；屆時必須證明 NO_OVERWRITE 寫入範圍與 GPU in-flight 範圍不重疊，並先查 capability。
- D3D11_COPY_DISCARD／D3D11_COPY_NO_OVERWRITE 是 CopySubresourceRegion1／UpdateSubresource1 的 copy/update flags，不能與 D3D11_MAP enum 混用。本遊戲沒有理由以 copy path 取代直接 Map instance buffer。

Constant buffer：

- 先使用一個固定大小、16-byte 對齊的 scene constant buffer；C 結構用 sizeof、offsetof、_Static_assert 驗證欄位與總長度。
- 每幀只更新真正改變的 camera/view-projection 常數；棋盤尺寸、cube 尺寸、固定光照參數可留在不變欄位。
- D3D11.1 ConstantBufferOffsetting／*SetConstantBuffers1 的 offset/range 以 16-byte constants 為單位，起始 offset 需符合 16-constant（256-byte）邊界及 API 的 range 限制。單一小型 cbuffer 不需要 constant-buffer suballocation，因此不採用此功能。
- 不把 cbuffer packing 規則套用到 instance vertex buffer；兩者是不同 ABI。

### 6.6 Pipeline state 與 draw submission

- 初始化時建立並重用 InputLayout、RasterizerState、DepthStencilState、BlendState（若需要）、VS、PS、VB、IB、instance buffer、RTV/DSV。
- 靜態 cube mesh 使用一份 VB/IB；每幀只更新 instance data，綁定 per-vertex slot 0 與 per-instance slot 1。
- 蛇身與 berry 都是 opaque geometry，第一版不啟用 alpha blending；用 kind/color 在 shader 選擇蛇色或 berry 紅色。
- 啟用 depth test/write；背面剔除依 cube winding 與 camera handedness 驗證。
- 不在每個 instance 之間改變 pipeline state，不逐節呼叫 Draw；以一次 DrawIndexedInstanced 提交所有 cube。
- 不要每幀 ClearState()；它會清除 immediate-context pipeline state，只在明確 teardown/resize 或診斷需要時使用。
- 不建立 deferred context／command list。此 renderer 只有一個小 draw batch，record/execute overhead 和複雜生命週期沒有可證明的收益。
- 不使用 geometry shader、tessellation、compute shader、UAV 或 multi-pass/deferred renderer；它們不解決此 workload 的已知瓶頸。

### 6.7 D3D11.1 capability record

取得 ID3D11Device1／ID3D11DeviceContext1 後，才使用對應 11.1 interface method。以 CheckFeatureSupport(D3D11_FEATURE_D3D11_OPTIONS, ...) 查詢並記錄本方案關心的 capability；不要只根據 Feature Level 推定所有 optional shader instructions 或硬體路徑。

至少記錄實際 Feature Level、driver type、adapter description、是否取得 D3D11.1 interfaces，以及 MapNoOverwriteOnDynamicConstantBuffer、MapNoOverwriteOnDynamicBufferSRV、ClearView、DiscardAPIsSeenByDriver、ConstantBufferOffsetting、ConstantBufferPartialUpdate 等 options（若 runtime 結構可查）。SAD4／ExtendedDoubles 僅記錄，不作為 renderer 必要條件。

這份 capability record 是診斷資訊，不是功能支援度排名。沒有被程式使用的功能，不應因支援旗標為 TRUE 而增加程式路徑。

### 6.8 D3D11.1 Renderer 的精確建立與每幀呼叫順序

以下列出實作者真正需要呼叫的 API；所有建立函式都要檢查 HRESULT，所有 context setter/draw 函式本身回傳 void，但仍須由 Debug Layer/InfoQueue 驗證其 binding 合法性。本文以 COM method 名稱表示 D3D 呼叫；C source 使用 Windows headers 提供的 `COBJMACROS` 呼叫形式（例如 `ID3D11DeviceContext_Map(context,...)`），不可寫成 C++ 的 `context->Map(...)`。若不使用 COBJMACROS，必須在一個 C wrapper 中一致封裝對應 vtable 呼叫，不得在各 source file 混用 calling style。

Device 與 DXGI 建立：

1. `D3D11CreateDevice`：首選 `D3D_DRIVER_TYPE_HARDWARE`、Feature Level 11_1/11_0 清單；回傳 `ID3D11Device`、immediate `ID3D11DeviceContext` 及實際 Feature Level。
2. 對 device/context 各自 `QueryInterface(IID_ID3D11Device1 / IID_ID3D11DeviceContext1)`；失敗時只可使用基礎 D3D11 API，不能呼叫 11.1 interface method。
3. 由 device `QueryInterface(IID_IDXGIDevice)`；接著 `IDXGIDevice::GetAdapter`、`IDXGIAdapter::GetParent(IID_IDXGIFactory2)`。
4. `IDXGIFactory2::CreateSwapChainForHwnd` 建立 `IDXGISwapChain1`。使用雙 buffer、`DXGI_FORMAT_R8G8B8A8_UNORM`、sample count 1、`DXGI_SWAP_EFFECT_FLIP_DISCARD`；此 effect 以 Windows 10/11 為目標，不當成 Windows 8 通用能力。
5. 不要另行呼叫 `D3D11CreateDeviceAndSwapChain`，避免把舊 swap-chain 建立路徑與 Factory2 flip-model 路徑混在同一方案。

固定 geometry 與 pipeline 建立：

1. `ID3D11Device::CreateBuffer` 建立 cube VB/IB、board VB、instance VB、scene constant buffer。Static VB/IB 用 IMMUTABLE，建立時必須提供完整且有效的 `D3D11_SUBRESOURCE_DATA`；instance VB 用 DYNAMIC + CPU_ACCESS_WRITE；scene CB 用 DEFAULT。IMMUTABLE resource 建立後不得 Map 或 UpdateSubresource。
2. `D3DCompile` 編譯 board/cube 的 VS/PS entry point；依序呼叫 `ID3D11Device::CreateVertexShader`、`ID3D11Device::CreatePixelShader`。每個 shader 的 code blob 至少保留到對應 `Create*Shader` 和 `CreateInputLayout` 成功，之後 Release；compile failure 時保存 compiler error blob 文字並釋放兩個 blob。

固定 shader entry points 與介面名稱：

- Board：`board_vs_main` / `board_ps_main`，profiles `vs_5_0` / `ps_5_0`；input 為 POSITION0 float3、TEXCOORD0 float2，output 為 SV_POSITION、board UV。
- Cube：`cube_vs_main` / `cube_ps_main`，profiles `vs_5_0` / `ps_5_0`；input 為 POSITION0 float3、NORMAL0 float3、INSTANCECENTER0 float3、INSTANCEKIND0 uint；VS output 為 SV_POSITION、world normal、`nointerpolation uint kind`。
- Board PS 只計算 UV checker/grid color；Cube PS 只計算 kind-selected base color × ambient/diffuse light，alpha 固定 1。
- 所有 PS 都不使用 texture sampler；首版不建立 SRV、SamplerState、BlendState 或 shader resource texture。


3. `CreateInputLayout` 分別建立 board layout 和 cube layout；signature 必須與各自 VS bytecode 相符。Board layout 的 POSITION0 為 `DXGI_FORMAT_R32G32B32_FLOAT` offset 0，TEXCOORD0 為 `DXGI_FORMAT_R32G32_FLOAT` offset 12，slot 0 stride 20；cube layout 採 7.3 表格的兩個 slot。
4. `ID3D11Device::CreateRasterizerState` 建立 back-face culling、solid fill、depth clip enabled 狀態；`ID3D11Device::CreateDepthStencilState` 設 depth enable/write、比較函式 LESS 或 LESS_EQUAL。第一版全部 opaque，不建立 BlendState、不開 alpha blending。
5. `ID3D11Device::CreateTexture2D` 建立 depth texture；`ID3D11Device::CreateDepthStencilView` 建立 DSV；swap chain `GetBuffer(0)` 後用 `ID3D11Device::CreateRenderTargetView` 建立 RTV。
6. Scene CB 先由 `UpdateSubresource` 寫入 camera/light/color constants；只有 camera、projection 或視覺參數改變時才更新，不逐 instance 更新 constant buffer。

每一個有效 render frame 的唯一順序（不論 instance revision 是否改變，Board 和 cube draw/Present 都照常執行）：

`renderer_render` 必須保留 `instance_count` 與已上傳 revision。GameState revision 相同且 upload-valid 時，保留 GPU buffer 原有內容；revision 不同或 invalid 時先重建 CPU staging data，完成 Map/Unmap 後才更新 uploaded revision。`renderer_resize` 不改變 instance list，故不使 revision invalid；device/resource recreation 則必須 invalid。



1. Host 先將本幀應執行的固定 simulation ticks 完成；renderer 收到 const GameState。
2. 若 `render_revision != uploaded_render_revision` 或 upload-valid flag 為 false，呼叫 `renderer_build_instances`，依序呼叫 `game_snake_cell_at`，將 Cell 轉成 XZ world center；berry 存在時加到最後一筆。
3. 只有在步驟 2 需要更新時，才呼叫 `ID3D11DeviceContext::Map(instanceVB, 0, D3D11_MAP_WRITE_DISCARD, 0, &mapped)`，copy `instanceCount * sizeof(CubeInstance)` bytes，再 `Unmap`；成功後更新 uploaded revision。版本相同時不執行 Map/Unmap，直接使用 instance VB 原有內容。Map/Unmap 之間不得呼叫 draw、Present、GetData 或其他 immediate-context command。

注意：這個 revision gate 只跳過 CPU instance generation 與 GPU instance-buffer upload，不跳過 draw。flip-discard swap chain 的 back-buffer contents 不保證跨 Present 保留；每個有效 frame 仍須重畫 Board、DrawIndexedInstanced 並 Present。
4. `OMSetRenderTargets(1,&RTV,DSV)`；`RSSetViewports(1,&viewport)`；`ClearRenderTargetView` 清 color；`ClearDepthStencilView` 清 depth（及需要時 stencil）。
5. Board pass：`IASetInputLayout(boardLayout)`、`IASetVertexBuffers(0,1,&boardVB,&boardStride,&boardOffset)`、`IASetPrimitiveTopology(D3D11_PRIMITIVE_TOPOLOGY_TRIANGLESTRIP)`、`VSSetShader(boardVS)`、`PSSetShader(boardPS)`、`VSSetConstantBuffers(0,1,&sceneCB)`、`PSSetConstantBuffers(0,1,&sceneCB)`、`RSSetState(rasterizerState)`、`OMSetDepthStencilState(depthState,0)`；呼叫 `Draw(4,0)`。Board/Cube 兩個 pass 都必須明確設定所需的 pipeline state，不得依賴上一幀殘留的 context state。
6. Cube pass：`IASetInputLayout(cubeLayout)`；準備 `ID3D11Buffer *vertexBuffers[2]={cubeVB,instanceVB}`、`UINT strides[2]={24,16}`、`UINT offsets[2]={0,0}`，再呼叫 `IASetVertexBuffers(0,2,vertexBuffers,strides,offsets)`；`IASetIndexBuffer(cubeIB,DXGI_FORMAT_R16_UINT,0)`；`IASetPrimitiveTopology(D3D11_PRIMITIVE_TOPOLOGY_TRIANGLELIST)`；`VSSetShader(cubeVS)`、`PSSetShader(cubePS)`、`VSSetConstantBuffers(0,1,&sceneCB)`、`PSSetConstantBuffers(0,1,&sceneCB)`；`RSSetState(rasterizerState)`、`OMSetDepthStencilState(depthState,0)`。
7. 呼叫 `DrawIndexedInstanced(36, instanceCount, 0, 0, 0)`；同一個 cube mesh 被每筆 instance data 重複使用。
8. 呼叫 `IDXGISwapChain::Present(1,0)`。若回傳 `DXGI_ERROR_DEVICE_REMOVED` 或 `DXGI_ERROR_DEVICE_RESET`，立即保存 Present HRESULT，並呼叫 `ID3D11Device::GetDeviceRemovedReason` 取得診斷原因；不要在每幀額外呼叫 `Flush`。
9. Flip-model Present 後，下一幀開始前重新綁定當前 back-buffer RTV；不要假設 OM binding 仍指向相同 back buffer。

每幀固定只有 Board 一次 draw + Cube 一次 instanced draw。除 shader/resource 初始化、resize、Debug 診斷和 profiling 外，正常 render path 不產生其他 resource、query 或 COM object。

### 6.9 Renderer 結構與容量規格

Cube instance types (must precede `Renderer`):

```c
typedef enum CubeKind {
    CUBE_SNAKE = 1,
    CUBE_BERRY = 2
} CubeKind;

typedef struct CubeInstance {
    float center[3];
    uint32_t kind;
} CubeInstance; /* exactly 16 bytes */
```

`offsetof(CubeInstance, kind)==12`；以 `_Static_assert` 驗證。GPU ABI 使用獨立的 `uint32_t kind` 欄位，不直接上傳 C enum 欄位，以免依賴 compiler 對 enum size 的設定。

CPU/HLSL 共用的 Scene constant buffer 唯一 layout：本節的 `CubeVertex`、`BoardVertex`、`CubeInstance`、`SceneConstants` 與 `Renderer`，依照本文指定次序共同構成 `renderer_d3d11.h` 的型別宣告；`CubeKind` 和 `CubeInstance` 必須先於 `Renderer` 宣告。



```c
typedef struct SceneConstants {
    float view_proj[16];   /* 64 bytes: row-major matrix */
    float light_dir[4];   /* 16 bytes */
    float ambient[4];     /* 16 bytes */
    float diffuse[4];     /* 16 bytes */
    float snake_color[4]; /* 16 bytes */
    float berry_color[4]; /* 16 bytes */
} SceneConstants;         /* exactly 144 bytes */
```

`sizeof(SceneConstants)==144`，各 float4 欄位 offset 為 64、80、96、112、128 bytes；C 使用 `sizeof`、`offsetof`、`_Static_assert` 驗證。HLSL 對應 `cbuffer SceneCB : register(b0)`，宣告 `row_major float4x4 view_proj` 及相同次序的五個 float4。Buffer 使用 `D3D11_BIND_CONSTANT_BUFFER`、`D3D11_USAGE_DEFAULT`、ByteWidth=144，只有 camera/lighting/color 變更時才呼叫 `UpdateSubresource`。禁止在 HLSL 與 C 兩邊各自再轉置矩陣。

`CubeVertex` 與 `BoardVertex` 的 C ABI：

```c
typedef struct CubeVertex {
    float position[3];
    float normal[3];
} CubeVertex; /* exactly 24 bytes */

typedef struct BoardVertex {
    float position[3];
    float uv[2];
} BoardVertex; /* exactly 20 bytes */
```

以 `_Static_assert(sizeof(CubeVertex)==24)`、`_Static_assert(sizeof(BoardVertex)==20)` 驗證，不得依賴編譯器對 `float3` 的隱含 padding。

`Renderer` 的具體欄位規格（定義在 `renderer_d3d11.h`）：

```c
typedef struct Renderer {
    ID3D11Device *device;
    ID3D11DeviceContext *context;
    ID3D11Device1 *device1;
    ID3D11DeviceContext1 *context1;
    IDXGIDevice *dxgi_device;
    IDXGIAdapter *adapter;
    IDXGIFactory2 *factory2;
    IDXGISwapChain1 *swap_chain;

    ID3D11RenderTargetView *rtv;
    ID3D11Texture2D *depth_texture;
    ID3D11DepthStencilView *dsv;

    ID3D11Buffer *board_vb;
    ID3D11Buffer *cube_vb;
    ID3D11Buffer *cube_ib;
    ID3D11Buffer *instance_vb;
    ID3D11Buffer *scene_cb;

    ID3D11VertexShader *board_vs;
    ID3D11PixelShader *board_ps;
    ID3D11InputLayout *board_layout;
    ID3D11VertexShader *cube_vs;
    ID3D11PixelShader *cube_ps;
    ID3D11InputLayout *cube_layout;
    ID3D11RasterizerState *rasterizer_state;
    ID3D11DepthStencilState *depth_state;

    CubeInstance cpu_instances[BOARD_CELLS];
    UINT instance_count;
    uint64_t uploaded_render_revision;
    bool upload_revision_valid;

    D3D11_VIEWPORT viewport;
    UINT width, height;
    D3D_FEATURE_LEVEL actual_feature_level;
    D3D_DRIVER_TYPE actual_driver_type;
    DXGI_ADAPTER_DESC adapter_desc;
    HRESULT last_hresult;
    bool initialized;
} Renderer;
```

`Renderer` 只保存擁有 reference 的 COM pointer。從 swap chain `GetBuffer(0)` 取得的暫時 `ID3D11Texture2D*` 在建立 RTV 後立即 Release，不另存為欄位；back buffer 的長期存活由 swap chain/RTV 管理。所有 COM pointer 初值必須為 NULL；每個建立步驟成功才寫入欄位。size resources 只包含 rtv/depth_texture/dsv，resize 不釋放 device、shader、static geometry 或 instance_vb。





`Renderer` 是所有 GPU COM reference 的唯一 owner，至少包含：

| 欄位 | 型別／容量 | 生命週期 |
|---|---|---|
| device/context | `ID3D11Device*`、`ID3D11DeviceContext*` | renderer init 至 shutdown |
| 11.1 interfaces | `ID3D11Device1*`、`ID3D11DeviceContext1*`，可為 NULL | QueryInterface 成功才持有 |
| DXGI | `IDXGIDevice*`、`IDXGIAdapter*`、`IDXGIFactory2*`、`IDXGISwapChain1*` | renderer init 至 shutdown |
| size resources | RTV、depth texture、DSV | resize 時整組 release/recreate |
| immutable geometry | board VB、cube VB/IB | 建立一次 |
| dynamic instance | instance VB，capacity 945 × 16 = 15,120 bytes | 建立一次；僅在 GameState instance-list revision 改變時更新 |
| shaders/layouts | board/cube VS/PS、board/cube InputLayout | 建立一次 |
| fixed state | rasterizer、depth-stencil state | 建立一次 |
| constants | scene CB，144 bytes | 建立一次；camera/lighting 變動時 UpdateSubresource |
| CPU staging | `CubeInstance cpu_instances[945]`、instance_count | Renderer 內固定容量，不配置 heap |
| upload revision | `uint64_t uploaded_render_revision`、`bool upload_revision_valid` | Renderer 內保存上次成功上傳版本；初始化／buffer 重建後 valid=false |
| diagnostics | actual Feature Level、adapter description、HRESULT、device-removed reason | init 時及錯誤時記錄 |
| size/state | width、height、viewport、initialized flag | resize/WM_SIZE 更新；minimized 狀態由 App 管理 |

`renderer_init` 若在第 k 個資源建立失敗，已建立的欄位必須能交給 `renderer_shutdown` 安全釋放；不得要求 caller 猜測初始化完成到哪一步。Renderer 的 bool/flags 不可取代 HRESULT 記錄。

## 7. 3D 場景與蛇身呈現

### 7.1 世界座標

遊戲狀態仍是 2D；renderer 將格點轉換成 XZ 平面：

- X 對應棋盤左右。
- Z 對應棋盤上下。
- Y 為高度，地板設在 y = 0。
- 格點中心映射為 `worldX = x + 0.5f`、`worldZ = z + 0.5f`。
- 蛇節方塊中心 y 設為半個蛇節高度，使其底面落在地板上。
- Berry 仍為紅色方塊；位置映射到相同格點中心。

使用單位 cube mesh，蛇節的 X/Z 尺寸略小於格距（例如 0.86），Y 高度約 0.55–0.7；相鄰蛇節之間保留微小間距，以便看出 3D 分節。這些只是初始視覺參數，最後依畫面比例調整，不影響遊戲邏輯。

### 7.2 俯瞰相機

不要把 camera 設為完全垂直向下，否則 cube 側面幾乎不可見，難以辨識高度。建議採略微傾斜的 top-down orthographic camera：

- camera target 是棋盤中心。
- camera 位於棋盤上方，並向棋盤一側偏移。
- up vector 使用世界 Y 軸。
- 使用 orthographic projection 保持格點比例，不因遠近造成蛇節大小差異。
- 視野需同時包含整個 35 × 27 棋盤及 cube 高度。
- 視窗 resize 後調整 projection；保持完整棋盤在視野內。

可先以 pitch 約 55–70 度（相對地板平面）測試，再依畫面調整。這是視覺建議，不是遊戲規則。

### 7.3 Mesh 與 instance data

本方案只保留一種正式 instance layout，不再保留 8-byte compact layout 分支。945 筆、每筆 16 bytes，每次完整 instance-list upload 最大為 15,120 bytes；只有 revision 改變時才會傳輸這份資料。對這個數量，省下約 7.5 KB 並不足以抵銷另一套 InputLayout、HLSL input signature、座標轉換路徑與 ABI 驗證成本。

靜態 cube mesh：

- `CubeVertex`：`float position[3]` + `float normal[3]`，stride = 24 bytes；C structure definition 以 6.9 節為準。
- 24 vertices：每個面 4 vertices，以面為單位提供獨立法線，避免 cube 面法線被錯誤平滑。
- 36 個 `uint16_t` indices：每面 2 triangles，共 12 triangles；index buffer size = 72 bytes。
- Cube VB/IB 使用 `D3D11_USAGE_IMMUTABLE`，建立後永不更新。
- Position、normal 順序、face winding、normal direction 必須由測試 cube 與 back-face culling 驗證。

單一 instance layout：

`CubeKind` 與 `CubeInstance` 的唯一 C ABI 定義位於 6.9 節，必須先於 `Renderer` 宣告。

ABI 必須為 16-byte stride；`offsetof(CubeInstance, kind)==12`。這個 layout 不攜帶逐 instance scale/color，因蛇節尺寸和顏色相同，berry 也只有固定尺寸和顏色；VS/PS 依 kind 使用固定常數。若日後真的加入不同蛇節尺寸或方向 transform，先證明視覺需求，再一次擴充 ABI，不預先預留未使用欄位。

Cube InputLayout：

| Semantic | Format | Slot | Offset | Classification | Step rate |
|---|---|---:|---:|---|---:|
| `POSITION0` | `DXGI_FORMAT_R32G32B32_FLOAT` | 0 | 0 | `D3D11_INPUT_PER_VERTEX_DATA` | 0 |
| `NORMAL0` | `DXGI_FORMAT_R32G32B32_FLOAT` | 0 | 12 | `D3D11_INPUT_PER_VERTEX_DATA` | 0 |
| `INSTANCECENTER0` | `DXGI_FORMAT_R32G32B32_FLOAT` | 1 | 0 | `D3D11_INPUT_PER_INSTANCE_DATA` | 1 |
| `INSTANCEKIND0` | `DXGI_FORMAT_R32_UINT` | 1 | 12 | `D3D11_INPUT_PER_INSTANCE_DATA` | 1 |

HLSL input semantic name/index、型別、順序及 slot/stride/offset 必須與 InputLayout 一致。kind 是整數，不可先轉 float 再猜 enum；將 kind 傳到 PS 時使用 `nointerpolation uint`。

Board geometry：

- `BoardVertex` 為 position float3 + UV float2，stride 20 bytes；C structure definition 以 6.9 節為準。
- 一個不可變 VB，4 vertices，以 `D3D11_PRIMITIVE_TOPOLOGY_TRIANGLESTRIP` 和 `Draw(4,0)` 畫兩個 triangles。
- Board Pixel Shader 直接用 UV 計算深淺棋盤格和細網格線，不建立 texture，不每格建立幾何物件。若網格線使用 screen-space derivative 做抗鋸齒，僅能在 PS 使用 `fwidth`；首版可先用固定寬度線，避免為視覺細節增加另一個 pass。

Instance count = `snake.length + (has_berry ? 1 : 0)`，必須不大於 945。CPU array 和 GPU instance buffer 都按 945 capacity 配置；滿盤時 `has_berry=0`。CPU 按 head→tail 輸出蛇節，berry 放在最後一筆；kind 只能是上表 enum 中的值。

### 7.4 Shader 與光照

先採用最簡化的 VS/PS：

- VS：讀取 `POSITION`、`NORMAL`、`INSTANCECENTER`、`INSTANCEKIND`；依 kind 使用固定 snake/berry 尺寸，先縮放 local position，再加 instance center，最後以 row-vector × row-major view-projection 轉成 clip position。Cube 不旋轉，因此 normal 不需要 general inverse-transpose matrix。
- PS：以 instance kind 選擇固定的 snake／berry 顏色，乘上一個 ambient + directional diffuse lighting。
- 不需要 texture、normal map、shadow map、geometry shader、tessellation 或 deferred rendering。
- 啟用 depth test；初期不必啟用 blending。
- Snake 全部 instance 使用同一色，避免 shader 按 head/body 分別著色。

矩陣的 row/column-major 與 `mul(vector, matrix)`／`mul(matrix, vector)` 慣例必須在 `math3d.h` 和 HLSL 中統一。不要同時在 CPU 和 shader 各自轉置矩陣。請用已知點（棋盤中心、四角、camera target）測試投影正確性。

### 7.5 蛇身、棋盤及視覺參數規格

外觀僅保留簡單幾何，不引入材質系統：

- Board 是暗色 XZ 平面，使用兩種低對比度深色交錯棋盤格和細網格線；不載入 texture，不建立每格 mesh。
- 所有 snake segment 使用完全相同的淺色（初始可用近白或淺青灰）；不再讓 head 與 body 使用兩種不同色。
- Berry 是單一紅色 cube，與蛇身 cube 同樣使用 cube mesh；可略小或略大，但尺寸在 shader 中固定，不新增 per-instance scale 欄位。
- Cube 的 24 vertices 讓六個面有獨立法線；以單一 directional light + ambient diffuse 表現面向和高度，不建立 shadow map。
- 各蛇節中心對應格點中心；cube 底面與 board 間留極小間隙，避免 z-fighting。間距是視覺參數，不可改變格點碰撞或 movement distance。
- Camera 使用 orthographic projection、略微傾斜的 top-down view，target 為棋盤中心；pitch 角度按視覺校準，保持全部 35×27 棋盤可見。
- 視窗 resize 只改 projection aspect/extent 和 size-dependent target；不得重建 cube VB/IB、instance VB、shader 或 state object。

建議先固定下列初始參數，再根據實機畫面調整：grid spacing=1.0；snake cube X/Z extent 約 0.84–0.90；snake cube height 約 0.55–0.70；berry 尺寸約 0.60–0.75；board y=0；snake cube 底面略高於 board。以上是視覺起點，不是硬體規格或物理尺寸。若頭部或身體增加圓角、眼睛、材質或陰影，必須另增 mesh/shader cost 和驗收案例，不要先納入首版。

## 8. D3D11 COM 與 Win32 資源生命週期

D3D11 的 device、context、buffer、shader、view、swap chain、DXGI factory 等都是 COM interface。取得一個 reference 後，必須有清楚的唯一 owner 和相對應的 Release。

建議 `Renderer` 結構集中持有所有 COM pointer；建立函式失敗時走一個 cleanup label，shutdown 時逐項 Release 並設 NULL。使用 MSYS2 MinGW 的 C COM macros（在 D3D headers 前定義 `COBJMACROS`），或明確封裝每個 Release 呼叫；不要讓 COM pointer 散落在全域變數。

需釋放／清空的項目至少包括：

- `ID3D11DeviceContext`（取得的 immediate context reference）。
- `ID3D11Device`。
- `IDXGISwapChain1`／使用的 swap chain interface。
- `IDXGIFactory2`、`IDXGIAdapter`、`IDXGIDevice`（若有額外取得）。
- RTV、DSV、depth texture。
- vertex shader、pixel shader、input layout。
- vertex buffer、index buffer、instance buffer、constant buffer。
- rasterizer state、depth-stencil state、blend state（若建立）。
- `D3DCompile` 回傳的 code/error ID3DBlob。

Release 順序應先釋放依賴 view/resource 的物件，再釋放其上游依賴。Resize 前需解除 context 對 back buffer/view 的引用。D3D11 immediate context 在本專案單執行緒使用即可，不需要 deferred context。

對 Win32 資源：

- HWND 存在期間取得 HDC；在 HWND 被 Destroy 前 ReleaseDC。
- 不需要保留 OpenGL 的 HGLRC、pixel format、WGL extension loader。
- Window class unregister 只在 window 已銷毀後執行。
- 不可在任何錯誤分支直接 return 而略過已建立資源的清理。

## 9. MSYS2 UCRT64 建置與獨立部署

### 9.1 工具鏈

從 **MSYS2 UCRT64 終端機**執行，不使用 MSYS shell 的 `/usr/bin/gcc`：

```sh
pacman -Syu
pacman -S --needed mingw-w64-ucrt-x86_64-toolchain mingw-w64-ucrt-x86_64-make
```

檢查：

```sh
which gcc
gcc -dumpmachine
gcc --version
```

預期使用 `/ucrt64/bin/gcc`，target 為 x86_64 MinGW-w64。MSYS2 文件說明 UCRT64 使用 UCRT，且其 PATH 以 `/ucrt64/bin` 優先。MSYS2 套件提供 MinGW-w64 Windows API headers；UCRT64 headers 可查到 `d3d11.h`、`d3d11_1.h` 等 D3D header。建置前仍須以實際安裝環境確認 import libraries 存在。

### 9.2 建議編譯參數

首版先以 C11、警告及一般最佳化建置；不要沿用 `-ffast-math`：

```sh
gcc -std=c11 -O2 -Wall -Wextra -Wpedantic \
    -Wconversion -Wshadow -Wstrict-prototypes \
    -DUNICODE -D_UNICODE -DWIN32_LEAN_AND_MEAN -DNOMINMAX \
    -mwindows -static-libgcc \
    -Iinclude \
    src/main_win32.c src/game.c src/renderer_d3d11.c src/math3d.c \
    -ld3d11 -ldxgi -ld3dcompiler -ldxguid -lgdi32 -luser32 \
    -o GL_snack.exe
```

備註：

- 此命令假設以 `WinMain` 而非 `wWinMain` 作為入口；若改用 `wWinMain`，依 MinGW startup 需求加入 `-municode`。
- `-ld3dcompiler` 是因為此方案初版使用 `D3DCompile` 編譯 HLSL；不使用 runtime compile、改嵌入預編譯 bytecode 時可移除此依賴。
- `-ldxguid` 用於連結需要的 DXGI／D3D IID symbols；若實際程式未引用外部 IID 常數，可依 linker 結果移除。
- Windows system libraries 由作業系統提供，不需要從 MSYS2 複製到發佈目錄。
- `-static-libgcc` 用來避免一般 GCC runtime DLL 依賴；不要為了「獨立」而盲目使用整包 `-static`，UCRT 本身是 Windows 系統元件，並非可任意消除的 MSYS2 runtime。
- 不使用 pthread，不連結 `libwinpthread`；使用 Win32 message loop 和單執行緒 D3D immediate context。
- 不使用 `-ffast-math`。遊戲規則是整數運算；矩陣浮點運算不需要用放寬 IEEE 行為換取未經量測的效能。

實際開始編譯時，以 `gcc -print-file-name=libd3d11.a`、`gcc -print-file-name=libdxgi.a` 等確認 import library 能被找到。若輸出仍只是檔名，表示當前工具鏈找不到該 library，應先修正 UCRT64 package/toolchain，而不是複製其他環境的 library 到專案。

### 9.3 HLSL 編譯方式與 DLL 取捨

兩種方案擇一：

**A. Runtime compile（初期較簡單）**

- 把 HLSL 以資源或內嵌字串帶入程式。
- 啟動時呼叫 `D3DCompile`，target 用 `vs_5_0`、`ps_5_0`。
- 釋放 `ID3DBlob`；shader 建立成功後不需保留 bytecode blob。
- 此方案會依賴 `d3dcompiler_47.dll`，需在目標 Windows 系統實測。

**B. Build-time compile + embedded bytecode（部署依賴較少）**

- 使用 Windows SDK 的 HLSL compiler 在開發／建置機編譯 shader。
- 把產生的 bytecode 轉為 C array header，和程式一起編譯。
- 執行時移除 `D3DCompile` 與 `d3dcompiler_47.dll` 依賴。
- 必須把 shader source、compiler command、target profile 和產生 header 的方式一起版本控制或自動化，否則 bytecode 可能與 source 不一致。

對「只能在 MSYS2 UCRT64 編譯」這項要求，A 最容易在同一工具鏈完成；對「發佈檔不應額外依賴 shader compiler DLL」這項要求，B 較好。建議先 A 驗證 renderer，再決定是否改 B。兩種方式都不需要使用舊版 DirectX SDK 的 D3DX helper。

### 9.4 DLL 依賴檢查

編譯完成後：

```sh
objdump -p GL_snack.exe | grep -i "DLL Name"
```

發佈前應檢查依賴：

- 不應出現 `msys-2.0.dll`。
- 不應出現 `libstdc++-6.dll`（本方案純 C）。
- 不應出現 `libwinpthread-1.dll`（本方案不使用 pthread）。
- 若 `-static-libgcc` 生效，不應依賴 `libgcc_s_seh-1.dll`。
- 可預期出現 Windows 系統元件，例如 `KERNEL32.dll`、`USER32.dll`、`GDI32.dll`、`ucrtbase.dll`、`D3D11.dll`、`DXGI.dll`；runtime shader compile 方案另外需要 `D3DCOMPILER_47.dll`。

UCRT 是 Windows 10 及更新版本的作業系統元件；舊版 Windows 是否具備 UCRT 取決於其更新狀態。故本專案目前不宣稱支援未更新的 Windows 7，也不應自行把系統 DLL 當作一般應用程式檔案任意複製。最可靠的部署基準是 Windows 10/11 x64，並在乾淨測試機確認系統 runtime。

### 9.5 真正的「獨立於 MSYS2」測試

不能只在 UCRT64 shell 裡執行成功就宣稱獨立。應：

1. 將 `GL_snack.exe` 複製到沒有 MSYS2 安裝的 Windows 10/11 x64 虛擬機或實機。
2. 從一般 `cmd.exe` 執行，不要讓 PATH 包含 `C:\msys64\ucrt64\bin` 或 `C:\msys64\usr\bin`。
3. 確認 window、D3D device、swap chain、shader、輸入、暫停、重開、resize 均正常。
4. 用 Dependencies 或 `dumpbin /dependents`（若有 Visual Studio 工具）核實非系統 DLL；並將結果與 `objdump -p` 清單比對。
5. 在沒有 D3D11.1 runtime／不支援 FL11_1 的環境測試預期錯誤訊息或明確 11_0 fallback。
6. 測試硬體 driver 建立失敗時的錯誤路徑；若提供 WARP fallback，UI 必須清楚顯示目前使用 WARP。
7. 若使用 runtime shader compile，特別確認 `d3dcompiler_47.dll` 可載入；否則應改用 embedded bytecode 或提供合法的系統相依部署說明。

## 10. 效能、低層級優化與量測政策

### 10.1 本 workload 的實際成本模型

棋盤只有 945 格，最大 draw instance 數也只有 945。CPU 遊戲核心每個 tick 的工作量極小；GPU 只處理少量 cube triangles。最可能影響體感的因素通常是 Present/vsync、訊息迴圈空轉、CPU/GPU 同步、driver overhead 或 resize/視窗狀態，而不是 ALU、texture bandwidth、groupshared 或 shader occupancy。

因此「侵略性優化」定義為：消除不必要的 allocation、resource creation、draw call、Map 次數、pipeline state churn、busy wait 和同步等待；不等於堆疊更多 D3D11.1 API。

### 10.2 必須採用的優化

1. CPU game core：固定容量 ring buffer + occupancy bitset；碰撞 O(1)，不在 tick 配置 heap。
2. Render batching：一份 cube VB/IB，一個 instance stream，一次 instanced draw（board geometry 可另一次 draw）。
3. GPU resource lifetime：初始化建立，resize 僅重建 size-dependent resources，shutdown 統一 Release；不在 frame/tick 建立 COM object。
4. Dynamic upload：一個 revision 對應一個完整連續 instance batch；只有 revision 改變才 Map WRITE_DISCARD 一次、寫入有效資料、Unmap 一次；同一 revision 的後續 frame 不重複 upload。
5. Static data：immutable cube/board geometry、固定 pipeline state、固定 shader；不把不變資料反覆上傳。
6. Presentation：Windows 10/11 使用 flip-model swap chain，初始雙 buffer、Present(1, 0)；不使用 GDI/OpenGL 混合繪製同一 HWND。
7. Frame pacing：QPC fixed-step simulation 與 render/present 分離；以訊息等待或 frame-latency waitable object 避免無限 PeekMessage 空轉。waitable object 僅在正確設定 swap-chain flag 並取得 handle 後使用；不得將它與 game tick 時鐘混為一談。
8. CPU/GPU ownership：immediate context 只由 renderer-owning thread 呼叫；不讓多個 worker 同時操作 immediate context。
9. Build：Release 使用合理 GCC optimization（例如 -O2 或經比較的 -O3）；不把 -ffast-math 當預設，因其可能改變浮點語意，且此遊戲沒有需要放寬 IEEE 行為的熱點。

### 10.3 有條件採用的優化

| 技術 | 本方案決策 | 啟用條件／風險 |
|---|---|---|

| WRITE_NO_OVERWRITE append ring | 暫不採用 | 必須有多 batch append 的真實需求、查 capability、證明不覆寫 GPU in-flight range |
| D3D11.1 dynamic constant-buffer NO_OVERWRITE | 暫不採用 | 只有多個 constant ranges 且 partial update/offsetting 確實減少 CPU cost 才評估 |
| ConstantBufferOffsetting / SetConstantBuffers1 | 暫不採用 | 單一 scene cbuffer 不需要 256-byte range allocator |
| Frame-latency waitable object | 可選 | 需要控制 queue depth/latency 時；測量 frame pacing，處理 handle 生命週期與 Present 結果 |
| GPU timestamp queries | 僅 profiling build | 用於區分 GPU pass 成本；延遲數 frame 非阻塞回收，不得每 frame busy-wait |
| Debug layer / InfoQueue | Debug build 優先 | 驗證 resource hazard、binding、lifetime；debug layer 會增加執行成本，不可用其數據代表 Release |
| DiscardView / DiscardResource | 不採用 | 本程式每幀完整 clear 並重繪 back buffer；沒有可證明的 partial-content discard 收益 |
| ClearView | 不採用 | 每幀清除整個小型 back buffer；rect clear 無實際需求 |
| Deferred context / command list | 不採用 | 一個 renderer thread、一至兩個 draw；record/execute overhead 沒有合理攤提對象 |

### 10.4 明確排除的 D3D11.1／GPU 技術

- Compute shader、groupshared、UAV、atomics、跨 dispatch synchronization：遊戲邏輯是小型 CPU 格點狀態機；搬到 GPU 會增加 readback/同步與除錯成本，沒有可平行化的大型 workload。
- 64 UAV slots、UAV-only forced sample count、OutputMergerLogicOp、CopyWithOverlap：本程式沒有多 UAV pipeline、UAV-only rendering、logic-op blending 或 overlapping texture copy 的需求。
- FP64、SAD4、msad4、min16 precision：shader 只做位置變換與簡單 diffuse lighting；float32 已足夠。FL11_1 不保證所有 optional instructions，且沒有數值工作負載可受益。
- Texture gather/sampling、normal map、shadow map、geometry/tessellation shader：不使用 texture-based material；增加資源與 shader complexity 不會解決已知瓶頸。
- GPU culling、indirect draw、多執行緒 renderer／deferred context：instance 數上限 945，CPU 端產生 instance list 已足夠；額外 setup 可能比直接 draw 更昂貴。

### 10.5 可重現的效能量測

每次優化都要有 baseline 與候選版相同場景、相同解析度、相同同步設定、相同 adapter/driver 的比較。至少分開量測：

- CPU game step：QPC 記錄平均、P95、最大值；測試短蛇與接近滿盤兩種狀態。
- CPU render submission：instance generation、Map/copy/Unmap、state binding、draw submission 分開計時；另外記錄 revision unchanged 的 frame 數、revision change 次數、實際 Map 次數與 upload-skip 次數。
- GPU pass：以 D3D11_QUERY_TIMESTAMP pair 包住 scene draw，並放在同一 D3D11_QUERY_TIMESTAMP_DISJOINT interval；用 Frequency 換算。Disjoint == TRUE 或 Frequency == 0 的樣本丟棄。
- Query readback：用 query ring 延遲數個 frame 呼叫 GetData；S_FALSE 表示尚未 ready，保留 slot；禁止 busy-loop，也不要為取得 timing 每次呼叫 Flush。
- Present/frame pacing：單獨記錄 CPU Present duration、frame interval、vsync 設定與視窗狀態。GPU scene duration 不等於整體 frame time/FPS。
- 正確性：比較畫面、instance count、蛇節順序、berry 位置；優化不得改變 deterministic game-state trace。

結果至少報告 median/P95、樣本數、warm-up、GPU/driver、解析度、vsync、build type。若差異落在量測雜訊內，保留較簡單的實作。不得只以理論頻寬、指令數或單次 FPS 宣稱提升。

### 10.6 Haswell HD Graphics 4400 的硬體模型

主參照型號限定為 Intel Core i5-4200U：Intel 規格頁列出 HD Graphics 4400、Graphics Base Frequency 200 MHz、Graphics Max Dynamic Frequency 1.00 GHz、Device ID 0xA16，以及系統記憶體 Max Memory Bandwidth 25.6 GB/s。Mesa PCI ID table 把 0x0A16 分類為 `hsw_gt2`，名稱為 Intel HD Graphics 4400。不得把其他 SKU 的最高時脈、記憶體頻寬或 GT2 配置當成每台 HD 4400 都相同。

硬體解讀：

- i5-4200U 的 HD 4400 是 Haswell 世代整合式 GPU；CPU 與 GPU 使用平台 system memory subsystem。Intel 的 25.6 GB/s 是此 SKU 在支援記憶體組態下列出的最大記憶體頻寬，不是本程式可獨占的 GPU 頻寬，也不是實際 Map 或 draw bandwidth。
- Intel 規格列出的 Graphics Max Dynamic Frequency 是上限，不表示遊戲 render 時 GPU 恆定運作於 1.00 GHz；實際頻率受電源、溫度、平台與 driver policy 影響。
- D3D11 dynamic buffer 的 Map pointer 是 API/driver 提供的 CPU mapping；不能宣稱它必然是無複製的 GPU-visible physical memory。WRITE_DISCARD 允許 runtime/driver 以 resource renaming 或其他實作方式避免覆寫 GPU 尚在讀取的舊資料，實作者只依賴 API contract。
- 945 個 cube instances 的完整 instance list 上限為 15,120 bytes/次 upload；revision unchanged 時不重複上傳。Cube geometry 576 bytes、indices 72 bytes；board VB 80 bytes。這是極小的 geometry/upload workload。除非解析度極高或顯示同步設定特殊，先驗上不應把 ALU、texture bandwidth、EU occupancy、groupshared 或 shader register pressure 當成主要瓶頸。
- Board plane 覆蓋大部分 client area，其 pixel coverage 可能比 cube geometry 更重要；Board PS 應只有 UV checker/grid 計算。不要引入透明、texture sampling、normal map、shadow map 或多 pass。
- 兩個 draw calls/frame 是本方案的 CPU/driver submission baseline；instancing 主要避免 945 次個別 draw 和 repeated mesh state，不是聲稱在此 workload 一定比兩次 draw 有高 FPS。
- Present(1,0) 的 vsync/frame pacing 很可能支配使用者看到的 frame interval；GPU timestamp 只量 GPU command 範圍，不等於 Present 等待、DWM 合成或 scanout latency。

此段以 i5-4200U 作具體產品參照；若目標實機是其他 HD 4400 SKU，必須先讀實際 PCI device ID、CPU/GPU clock、memory channel/type、BIOS shared memory 與 driver version，再更新規格，不可只憑「HD 4400」品牌標籤推定完全相同。

### 10.7 從 D3D11 call 到 Haswell 3D pipeline 的對照

下表是硬體/driver 的概念映射，不是 D3D11 API 的內部實作保證：

| 應用程式／D3D11 動作 | Intel Haswell hardware 概念 | 程式設計意義 |
|---|---|---|
| CPU 寫 GameState、生成 CubeInstance | CPU-side work，尚未進 3D pipeline | 遊戲碰撞仍由 CPU bitset 完成 |
| revision change 時的 Map WRITE_DISCARD / memcpy / Unmap | driver 管理 dynamic resource 的 CPU/GPU 可見儲存 | 單一連續 stream；同 revision 的 render frame 不 Map；不假設實體零複製 |
| IASetVertexBuffers / IASetIndexBuffer / DrawIndexedInstanced | VF (Vertex Fetch) 取得 vertex/index/instance element，按 input format 重組 | slot/stride/offset/step rate 和 HLSL signature 必須一致 |
| VSSetShader / VS constants | VS threads 在 EU 執行 vertex shader | 每個 cube 頂點使用 instance center、kind、ViewProjection 做 transform |
| Clip / primitive processing | CLIP fixed-function clipping、primitive assembly/metadata | 不需要 Geometry Shader/Tessellation |
| triangle setup | SF (Strip/Fan) fixed-function setup | triangle winding/culling 必須正確 |
| rasterization | WM (Windower/Masker) 產生 coverage | cube/board 的螢幕覆蓋面積決定 fragment 工作量 |
| PSSetShader | Pixel Shader threads 在 EU 執行 | 只做 ambient + directional diffuse / checkerboard |
| depth test/write、color output | depth/stencil 及 Pixel Backend/Color Calculator | opaque pass、depth write；不啟用 blending |
| Present(1,0) | DXGI/WDDM/display scheduling path | 不可將 GPU draw timestamp 當作 end-to-end frame latency |

Haswell PRM 將 Command Stream、Vertex Fetch、Vertex Shader、CLIP、SF、WM 和 Pixel Backend 列為 3D pipeline stages；其中 Command Streamer (CS) 負責傳送 3D pipeline commands 並將 constant data 放入 URB。這裡的 CS 是硬體 Command Streamer，不是 D3D11 Compute Shader。VF 讀取與重組 vertex data 並寫入 Vertex URB Entries；CLIP/SF 為 fixed-function stage；WM 做 rasterization/visibility coverage；Pixel Backend 完成 pixel/depth/color 相關處理。這些是硬體引擎規格，不表示應用程式能直接控制這些單元的排程。

### 10.8 Mesa 原始碼視角及其限制

**版本與硬體代際限制：** Mesa 官方 Amber 文件指出，Mesa 21.3 之後非-Gallium DRI drivers（包含 i965）已從主線移除，只在 Amber branch 維護 critical fixes。Mesa Project 目前的 driver overview 將 Crocus 列為 Intel Gen7 及更早世代的 Gallium driver；公開 Crocus 原始碼中可見 `GFX_VERx10 == 75` 的 Haswell/Gen7.5 專用分支。這些資料用來理解 Linux Mesa 的 Haswell draw/state/command path，不代表 Windows D3D11 app 會呼叫 Mesa 函式，也不表示兩個作業系統的 driver 實作一對一相同。

以公開 Mesa i965 source 中可見的職責作對照：

- `brw_draw.c::brw_draw_prims`：接收並展開 draw primitive 呼叫；`brw_init_draw_functions` 將 Mesa Draw entry point 接到 `brw_draw_prims`。
- `brw_draw_upload.c::brw_prepare_vertices`：根據 vertex shader 需要的 input attributes 準備 vertex data/array state。
- `genX_state_upload.c`：把 driver state 轉為 Gen hardware state packets；可看到 `3DSTATE_VERTEX_BUFFERS`、`3DSTATE_VERTEX_ELEMENTS`、push-constant packets，以及 Haswell/GFX_VERx10==75 state atom list 包含 `gfx7_l3_state`、`gfx7_push_constant_space`、`gfx7_urb` 等設定。
- `gfx7_urb.c`：依 shader stage、entry size、GS/tessellation presence 與 device info 配置 URB；應用程式不應手動配置 URB。
- `brw_batch.c`：處理 command batch emission/submission 的 driver-side 工作。
- `brw_context.c`／`hsw_queryobj.c`：Haswell-specific query function setup；不能由 source path 推論每一個 timestamp/query 在所有 driver version 的成本一致。

對本程式最重要的映射是：D3D11 InputLayout/VertexBuffer/IndexBuffer/instance step rate 最終要被 Intel Windows driver 轉換成 VF 可消化的 vertex state；D3D11 shader/constants 轉成 VS/PS state 與 GPU-visible data；DrawIndexedInstanced 變成 primitive processing/draw command；driver 管理 command batches、state packets、resource residency 與 synchronization。Mesa i965 source 可以幫助理解這一類 driver 工作，但 D3D11 app 在 Windows 上使用的是 Windows Intel WDDM UMD/KMD，不會呼叫 Mesa 的 `brw_*` 函式。

不要從 Mesa source 將 `gfx7_l3_state`、URB partition、EU threads、register allocation 或 batch packet 數寫死在 GL_snack；這些是 driver/hardware scheduling responsibility。使用 D3D11 API、穩定 input layout、少量 state change 和簡單 shader 即足夠。

### 10.9 Crocus Gallium draw/state 路徑：與 i965 分開理解

Crocus 是目前 Mesa 針對 Intel Gen7 及更早硬體的 Gallium driver；Mesa Project driver page 明確指出它源自 Iris 與舊 i965 driver，但不是 Intel 官方支援／背書的 driver。Haswell 的 Gen7.5 路徑可在 Crocus source 中看到 `GFX_VERx10 == 75` 的專用分支。這條路徑適合作為現代 Mesa Gallium 架構的補充參照，但它仍是 Linux OpenGL/Gallium driver，不是 Windows D3D11 UMD。

公開 Crocus source 的 draw path：

1. `crocus_state.c` 初始化 `pipe_context` 時，把 `ctx->draw_vbo` 設為 `crocus_draw_vbo`；vertex buffer 等 state setters 也由同一 context 接收。
2. Gallium frontend 呼叫 `pipe_context::draw_vbo` 後進入 `crocus_draw_vbo`。此函式檢查 zero-count/zero-instance、conditional rendering、shader update、必要的 resolve/flush，再進入 direct 或 indirect draw path。
3. Direct draw 進入 `crocus_simple_draw_vbo`：呼叫 `crocus_batch_maybe_flush` 和 `crocus_require_statebuffer_space` 確保 batch/state storage 空間，再呼叫 `crocus_update_draw_parameters`，最後透過 generation vtable 呼叫 `upload_render_state`。
4. `crocus_state.c::crocus_upload_render_state` 讀取 context dirty flags，將已變更的 pipeline/resource state pack 成 Gen-specific command packets 並寫入 render batch。Crocus source comment 將「create/bind/track state」與「draw-time upload」分成兩個階段；可重用 state 會盡可能預先轉成 command packet，draw 時再複製到 batch。
5. Crocus 最後提交 Intel hardware command stream；GPU 依 Command Streamer、VF、VS、CLIP、SF、WM、Pixel Backend 等 Haswell pipeline stages 執行。這些 driver helper 不應成為 GL_snack 自己的函式；應用程式只呼叫 D3D11 API，讓 Windows Intel WDDM driver 完成對應轉換。

這條 Crocus 路徑提供的設計啟示只有三個：固定 state/resource 可重用；只對 dirty state 重新產生／提交硬體 state；draw command 與 state upload 分離。本專案已用固定 VB/IB、固定 shader/layout/state objects 和兩次 draw 實現相同方向，不應在使用者程式再複製 Gallium dirty-state machinery 或 Intel packet packing。

## 11. 重寫分階段與驗收條件

### Phase 0 — 保留原版基準

- 保留目前 `snake.c` 和 README 作為 legacy reference。
- 不在第一階段混改舊程式的 OpenGL 與遊戲邏輯。
- 以本文件列出的規則寫出遊戲核心測試案例。

**完成條件：** 原始版本可供比對；碰撞與記憶體風險已轉成明確測試，不再依賴肉眼判斷。

### Phase 1 — 純 C 遊戲核心

- 建立 `game.h/game.c`。
- 實作 35 × 27 格、ring buffer、occupancy bitset。
- 實作 direction queue、牆壁、自撞、tail exception、成長、berry 生成、勝利／死亡／restart。
- 不引用 windows.h、d3d11.h、dxgi.h。
- 建立獨立 `test_game.c`。

**完成條件：** 下節所有遊戲核心測試通過；Debug invariant 全部成立；沒有動態配置。

### Phase 2 — Win32 host

- 建立 HWND、鍵盤輸入和固定步長 simulation loop。
- 先暫時以簡單文字／GDI debug overlay 顯示遊戲狀態，或只驗證遊戲核心不畫圖。
- 修正 WM_PAINT、WM_SIZE、最小化、close、restart、pause。
- 所有失敗路徑進入統一 cleanup。

**完成條件：** 不建立 D3D device 也能驗證輸入與模擬時鐘正確，且退出不遺留 HWND/HDC。

### Phase 3 — D3D11.1 最小 renderer

- 建立 device 並記錄實際 Feature Level。
- 實作 11_1 預設要求與明確 11_0 相容模式。
- Debug build 嘗試啟用 D3D11_CREATE_DEVICE_DEBUG；若目標機缺少 Graphics Tools/SDK debug layer，應明確記錄並以非 debug device 繼續一般功能測試，不得把缺少 debug layer 誤判成硬體 FL 不支援。
- 建立 swap chain、RTV、depth buffer、viewport。
- 先畫單一彩色三角形／cube；測試 resize 和 Present。
- 加入 shader compilation error log。

**完成條件：** 在目標機成功取得 FL11_1，或依政策顯示明確失敗／降級；resize、minimize、restore 都不觸發 DXGI error。

### Phase 4 — Instanced 3D snake

- 建立固定 cube vertex/index buffer 與固定 pipeline states。
- 建立最大容量為 945 instances 的 dynamic instance buffer。蛇節數與 berry instance 的總和不會超過棋盤格數；滿盤時沒有 berry。
- 採唯一 16-byte `CubeInstance` layout；不建立 8-byte compact 變體。
- 只在蛇節／berry instance list 改變時 Map WRITE_DISCARD 一次，寫入完整陣列再 Unmap；同一遊戲狀態下的後續 render frame 不重複上傳。
- 由 GameState 產生 snake + berry instance data。
- 加入 depth test、法線、簡單 directional lighting、orthographic top-down camera。
- snake 全節同色，berry 為紅色方塊。

**完成條件：** 長蛇、蛇頭、尾端、berry 的位置與遊戲格點一致；沒有每節獨立 draw call 或 per-frame COM resource 建立。

### Phase 5 — 整合、錯誤路徑與部署

- 測試遊戲結束畫面、暫停／恢復、restart、滿盤勝利。
- 測試 renderer resize、裝置建立失敗、shader 編譯失敗、Present error。
- Debug build 啟用 D3D11 debug layer/InfoQueue（若系統安裝 Graphics Tools/SDK layer）；檢查 resource hazard、invalid binding 與 live object；Release build 不以 debug-layer timing 作效能結論。
- 以 CPU QPC 與 GPU timestamp query 分離測量 game step、instance upload、draw、Present/frame pacing；確認 query readback 非阻塞。
- Release build、DLL 依賴掃描、乾淨 Windows 測試。
- 更新 README 的建置、執行與相依需求，移除 OpenGL 連結指示。

**完成條件：** UCRT64 可重現建置；乾淨 Windows 10/11 x64 不需 MSYS2 PATH 即可執行；所有 COM／Win32 resource 有明確釋放路徑。

### 11.1 按照手寫順序的實作檢查點

每個階段由實作者自行撰寫該模組的 header/source，完成一項就編譯與測試，不要求一次產生整套程式：

1. 先手寫 `game.h` 中的 enum、Cell、Snake、GameState 及函式宣告；檢查 `sizeof`、欄位語意、ring buffer index 公式。
2. 手寫 `game.c` 的 bounds/index/occupancy helpers，再寫初始化、轉向、step、berry 及 invariant validator；先完成純 C 測試。
3. 手寫 `math3d.h/.c` 的 Vec3/Mat4 與 view/projection；用已知座標測試矩陣 convention，不先連 D3D。
4. 手寫 Win32 host、QPC loop、message handling；先證明無 renderer 也能穩定遊戲。
5. 手寫 Renderer 結構與 device/swap chain/resize/cleanup；先畫單一靜態 cube，檢查 feature level、Debug Layer、Present 和 resize。
6. 手寫 cube/board HLSL、Vertex/InputLayout/constant buffer ABI；單獨驗證 shader compile 和 CreateInputLayout。
7. 最後才接 instance data、revision-gated Map/Unmap 與 DrawIndexedInstanced；先 3 節、再逐步測長蛇、滿盤。
8. 只有完成 correctness baseline 後才量測 16-byte instance upload、Present pacing、GPU timestamp；不為「看起來更底層」而增加 optional paths。

每次只開放一個階段的改動。若測試失敗，先修該階段的 invariant，不得跳過測試以便進入下一階段。

## 12. 必須加入的測試案例

遊戲核心測試不依賴 GPU，至少應涵蓋：

| 測試 | 預期結果 |
|---|---|
| 初始狀態 | 長度 3，三節相鄰，方向固定，berry 不在蛇身 |
| 直線前進 | head 前進一格，tail 同時前進，長度不變 |
| 合法 90° 轉向 | 每 tick 最多轉一次 |
| 直接反方向輸入 | 拒絕 |
| 同一 tick 連續按兩個轉向鍵 | 不能連續拐兩次 |
| 撞左／右／上／下牆 | GAME_OVER，不寫入越界座標 |
| 撞身體中段 | 當次 tick 立即 GAME_OVER |
| 不成長時進入舊 tail 格 | 允許 |
| 成長時進入仍被佔用的 tail 格 | 判定自撞 |
| 吃 berry | length 和 score 各增加一次 |
| 產生 berry | 不得位於任何蛇節上 |
| 即將成為新 head 的格點 | 不得生成 berry 在該格 |
| 全盤佔滿 | GAME_WON，不無限重抽 |
| ring buffer 繞回陣列尾端 | head/tail/length/occupancy 仍正確 |
| restart | 所有 state 回到初始狀態 |
| 長度達 BOARD_CELLS | 不越界、不依賴額外配置 |

Renderer／Win32 integration 測試：

- FL11_1 實際建立成功時回報 11_1，而不是只顯示 D3D11 初始化成功。
- 沒有 11.1 runtime 時，重試 11_0 的行為與 strict/fallback policy 一致。
- resize 前 release back-buffer references；反覆 resize 不累積 COM object。
- 最小化、restore、遮蔽、視窗暴露後仍可正確重繪。
- D3D device／shader／buffer 任一初始化失敗時，清理先前成功建立的物件。
- close 時先釋放 renderer 和 HDC，再 DestroyWindow。

- 長度 945 的極端測試不會超出 945 instances 的容量（實際滿盤時遊戲狀態為 WON，沒有 berry instance）。
- 連續多個 render frame 沒有 simulation/berry 變更時，`render_revision` 不變、instance buffer Map 次數必須為 0；蛇／berry instance list 變更後，下一次 render 只 Map/Unmap 一次；同版本後續 frame 不重複上傳。
- renderer init/device recreation 後，即使 GameState revision 不變，upload-valid flag 必須為 false，第一次 render 必須完整重新上傳。
- renderer resize 不重建 instance VB，也不使 uploaded revision 失效；只重建 size-dependent resources。
- `game_reset` 從 revision N 重開後必須得到不同的非零 revision，不能回到 1；Renderer 必須因此重新 upload，即使 reset 的初始蛇身座標與先前某一局曾經相同。

### 12.1 ABI 與 GPU integration 測試

除了既有測試，必須加入以下 GPU-side assertions/inspection：

- `sizeof(CubeVertex)==24`、`sizeof(CubeInstance)==16`、`offsetof(CubeInstance,kind)==12`。
- `sizeof(SceneConstants)==144`，所有 cbuffer fields offset 與 HLSL 16-byte register packing 對齊；CPU matrix convention 與 HLSL `row_major`/`mul` 完全一致。
- Cube VB=576 bytes、IB=72 bytes、Board VB=80 bytes、instance VB=15,120 bytes；建立 buffer 的 ByteWidth 與 CPU stride/capacity 一致。
- Cube InputLayout slot0 stride 24、slot1 stride 16、instance step rate 1；用 shader signature 驗證 semantic/index/format。
- Instance count 為 0 或大於 945 時不 draw；合法遊戲中長度至少 1，故正常 snake instance count 也至少 1。
- Draw call count 每 frame 為 2：Board `Draw(4,0)` 和 Cube `DrawIndexedInstanced(36,count,0,0,0)`。
- PIX/RenderDoc capture（目標系統支援時）核對 Board pass、cube VB/IB、instance slot、constant buffer、depth state、RTV/DSV、viewport 和 Present frame；capture 是診斷，不拿來取代實機效能量測。
- Debug Layer/InfoQueue 不得出現 invalid InputLayout、buffer overrun、hazard、invalid view、wrong constant buffer range 或 live object leak。
- 最小化時不 Map、不 Draw、不 Present；restore 後重綁 RTV/DSV 和 viewport 再 render。
- Resize 後 back-buffer references 全數釋放，固定 geometry/shader/instance VB identity 不變。

## 13. 實作時應避免的方向

- 不要把蛇身 mesh 當成碰撞幾何；碰撞資料只存在 GameState 的格點與 occupancy。
- 不要把 `turn > 2` 當成碰撞結果或 occupancy 查詢前的必要開關；至少四頂點是幾何必要條件，但 bitset 查詢本身已是 O(1)。若未來真的改用多邊形演算法，轉角數只能作 early-out，且必須精確追蹤目前仍存活的實際轉角。
- 不要把「至少四個頂點」誤讀成「只需檢查四個頂點」，也不要用 AABB／四角包圍盒當成精確佔用測試；包圍盒內可能含有蛇身未佔用的格子。
- 不要為每一節蛇建立獨立 vertex buffer、index buffer、shader 或 texture。
- 不要每幀建立／銷毀 D3D11 resource。
- 不要在 WM_PAINT、WM_TIMER、鍵盤事件中混合遊戲規則和 GPU resource 操作。
- 不要把 D3D11 device feature level、D3D11.1 interface version、DXGI version 當成同一個版本號。
- 不要假設含有 11_1 的 feature-level array 在舊 runtime 上會自動 fallback。
- 不要把 MSYS2 `/usr/bin` 的 MSYS runtime 當成 UCRT64 runtime。
- 不要以「在開發機能執行」代替乾淨 Windows 的 DLL 依賴檢查。
- 不要使用 `-ffast-math` 作為預設優化旗標，也不要在沒有 profiler 數據前加入多執行緒或更複雜的 renderer 架構。

## 14. 官方技術文件

以下均為本方案引用的官方 API／工具鏈文件；它們不是同儕審查論文，而是對應 Windows API 與 MSYS2 工具鏈的一手規格文件。

1. Microsoft Learn — [D3D11CreateDevice function](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-d3d11createdevice)：Feature Level 清單、建立 device、E_INVALIDARG 與舊 runtime 行為。
2. Microsoft Learn — [Direct3D 11.1 Features](https://learn.microsoft.com/en-us/windows/win32/direct3d11/direct3d-11-1-features)：D3D11.1 功能與 Windows 8／Windows 7 Platform Update 支援範圍。
3. Microsoft Learn — [ID3D11Device1 interface](https://learn.microsoft.com/en-us/windows/win32/api/d3d11_1/nn-d3d11_1-id3d11device1)：D3D11.1 device interface 及支援系統。
4. Microsoft Learn — [IDXGIFactory2::CreateSwapChainForHwnd](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgifactory2-createswapchainforhwnd)：HWND swap chain 建立 API。
5. Microsoft Learn — [For best performance, use DXGI flip model](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/for-best-performance--use-dxgi-flip-model)：flip model 的 buffer 數量與呈現規則。
6. Microsoft Learn — [IDXGISwapChain::ResizeBuffers](https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-resizebuffers)：resize 前釋放 back-buffer direct/indirect references 的要求。
7. Microsoft Learn — [ID3D11DeviceContext::Map](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-map)：Map API 和動態資源更新。
8. Microsoft Learn — [How to Use Dynamic Resources](https://learn.microsoft.com/en-us/windows/win32/direct3d11/how-to--use-dynamic-resources)：DYNAMIC resource、CPU write 與 Map/Unmap。
9. Microsoft Learn — [D3DCompile function](https://learn.microsoft.com/en-us/windows/win32/api/d3dcompiler/nf-d3dcompiler-d3dcompile)：HLSL runtime compile API、header/library/DLL。
10. Microsoft Learn — [Universal CRT deployment](https://learn.microsoft.com/en-us/cpp/windows/universal-crt-deployment)：UCRT 是 Windows 元件、Windows 10 起內建及舊系統更新／部署限制。
11. MSYS2 — [Environments](https://www.msys2.org/docs/environments/)：UCRT64 的 compiler、架構、C runtime 與 PATH 說明。
12. MSYS2 Packages — [mingw-w64-ucrt-x86_64-gcc](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-gcc)：UCRT64 GCC 套件。
13. MSYS2 Packages — [mingw-w64-ucrt-x86_64-headers](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-headers)：UCRT64 Windows headers（包含 D3D11 headers）。
14. Microsoft Learn — [D3D11_FEATURE_DATA_D3D11_OPTIONS](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_feature_data_d3d11_options)：D3D11.1 optional capability flags，包括 NO_OVERWRITE、constant-buffer offsetting、ClearView 等。
15. Microsoft Learn — [D3D11_MAP enumeration](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_map)：WRITE_DISCARD／WRITE_NO_OVERWRITE 的語意與資源限制。
16. Microsoft Learn — [How to: Use dynamic resources](https://learn.microsoft.com/en-us/windows/win32/direct3d11/how-to--use-dynamic-resources)：dynamic resource Map/Unmap 更新模式。
17. Microsoft Learn — [ID3D11DeviceContext::DrawIndexedInstanced](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-drawindexedinstanced)：instanced draw API。
18. Microsoft Learn — [DXGI flip model](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/dxgi-flip-model) 與 [For best performance, use DXGI flip model](https://learn.microsoft.com/en-us/windows/desktop/direct3ddxgi/for-best-performance--use-dxgi-flip-model)：flip presentation 的條件與效益。
19. Microsoft Learn — [Software Layers](https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-devices-layers) 與 [Layer Interfaces](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d11-graphics-reference-d3d11-layer-interfaces)：Debug Layer、ID3D11InfoQueue 與驗證用途。
20. Microsoft Learn — [D3D11_QUERY enumeration](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_query)、[D3D11_QUERY_DATA_TIMESTAMP_DISJOINT](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_query_data_timestamp_disjoint)、[ID3D11DeviceContext::GetData](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-getdata)：GPU timestamp 的頻率、disjoint 與非同步讀取規則。

---

## 15. Haswell / Mesa / D3D11 參考資料與來源範圍

來源版本說明：i965 source links 指向公開可讀的 ChromiumOS Mesa mirror；個別檔案的 master snapshot 不代表 Mesa 主線仍包含 i965。i965 主線移除與 Amber maintenance 狀態以 Mesa 官方 Amber 文件為準。



下列來源已逐一核對存在與頁面／檔案標題。官方 API 文件作者欄未標示個人作者者，明確記為「未標示個人作者；發布者 Microsoft」。Mesa source 檔的著作權標頭通常列出 copyright holder 而非唯一作者，不據此猜測單一作者。本文沒有複製非中文原文段落。

### 15.1 Intel 硬體與 Haswell PRM

1. Intel Corporation, “Intel® Core™ i5-4200U Processor Specifications”。
   https://www.intel.com/content/www/us/en/products/sku/75459/intel-core-i54200u-processor-3m-cache-up-to-2-60-ghz/specifications.html
   用途：產品代號 Haswell、HD Graphics 4400、200 MHz base、1.00 GHz max dynamic、Device ID 0xA16、Max Memory Bandwidth 25.6 GB/s。Max Memory Bandwidth 是平台記憶體規格，不是 GPU 專屬實測頻寬。

2. Intel Corporation, “Intel Open Source Graphics Programmer’s Reference Manual (PRM) for the 2013 Intel® Core™ Processor Family, including Intel HD Graphics, Intel Iris™ Graphics and Intel Iris Pro Graphics; Volume 7: 3D Media GPGPU Engine (Haswell)” (2014-01-21)。
   https://cdrdv2-public.intel.com/690973/intel-gfx-prm-osrc-hsw-3d-media-gpgpu-engine_0.pdf
   相關紙本頁碼：435（3D Pipeline Stages）、455 起（Vertex Fetch）、604 起（Pixel）、636 起（Pixel Backend）。用來核對 CS/VF/VS/CLIP/SF/WM/Pixel Backend 的硬體責任；不是 D3D11 programming API。

3. Intel Corporation, “2013 Intel® Core™ Processor Family (Formerly Haswell)” Developer Reference。
   https://www.intel.com/content/www/us/en/docs/graphics-for-linux/developer-reference/1-0/intel-core-processor-2013.html
   用途：Haswell graphics developer reference 與 PRM 文件索引。

### 15.2 Mesa source 與維護狀態

4. Mesa Project, “Amber Branch” documentation（未標示個人作者）。
   https://docs.mesa3d.org/amber.html
   用途：確認 Mesa 21.3 之後 i965 非-Gallium DRI driver 從主線移除、轉由 Amber branch 維護，以及 Intel 舊 GPU 應依硬體選擇 Crocus/Iris。這是維護狀態的重要限定。

5. Mesa source, `include/pci_ids/i965_pci_ids.h`（單一個人作者未標示；來源碼檔案）。
   https://github.com/grate-driver/mesa/blob/master/include/pci_ids/i965_pci_ids.h
   用途：PCI ID 0x0A16 對應 HSW GT2 / HD Graphics 4400。實際目標機仍應讀取 PCI vendor/device ID，避免依行銷名稱誤判。

6. Mesa i965 source, `brw_draw.c`（檔案標頭列 VMware, Inc. 著作權；未標示唯一個人作者）。
   https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/brw_draw.c
   用途：`brw_draw_prims` draw path 和 Draw entry registration。

7. Mesa i965 source, `brw_draw_upload.c`（檔案標頭列 VMware, Inc. 著作權；未標示唯一個人作者）。
   https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/brw_draw_upload.c
   用途：`brw_prepare_vertices` 和 VS input attributes/vertex data preparation。

8. Mesa i965 source, `genX_state_upload.c`（檔案標頭列 Intel Corporation © 2017；未標示唯一個人作者）。
   https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/genX_state_upload.c
   用途：Haswell/Gen7.5 state atoms、vertex buffer/element packets、push constants、URB/L3 state 的 driver-side 設定。

9. Mesa i965 source, `gfx7_urb.c`（檔案標頭列 Intel Corporation © 2011；未標示唯一個人作者）。
   https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/gfx7_urb.c
   用途：Gen7/Haswell URB 配置演算法；本遊戲不應自行配置 URB。

10. Mesa i965 source, `brw_batch.c`（檔案標頭列 VMware, Inc. 著作權；未標示唯一個人作者）。
    https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/brw_batch.c
    用途：driver batch command emission/submission 的實作參照。

11. Mesa current Gallium Crocus draw implementation, `crocus_draw.c`。
    https://cgit.freedesktop.org/mesa/mesa/tree/src/gallium/drivers/crocus/crocus_draw.c?id=f3630548f1da904ec6c63b43ece7e68afdb8867e
    用途：Haswell 舊世代 Mesa Gallium draw path 的補充參照；cgit 可見 source tree。i965 和 Crocus 是不同 driver 架構，不將函式逐一等同。

補充來源：Mesa Project, “Home — The Mesa 3D Graphics Library”（未標示個人作者）。
    https://mesa3d.org/
    用途：核對 Mesa Project 對 Crocus 的目前 driver 定位；其頁面說明 Crocus 支援 Intel Gen7 及更早世代。Haswell 的 Gen7.5 conditional code 另由 Crocus 原始碼核對。

補充原始碼：Mesa Crocus `crocus_state.c` 與 `crocus_context.h`。
    https://fossies.org/linux/mesa/src/gallium/drivers/crocus/crocus_state.c
    https://fossies.org/linux/mesa/src/gallium/drivers/crocus/crocus_context.h
    用途：公開 source 中可核對 `GFX_VERx10 == 75` 分支、`pipe_context` draw callback 和 state upload helper 的宣告／實作責任；這是 source inspection，不代表所有 Haswell GPU 的效能或功能相同。

### 15.3 Microsoft D3D11 / DXGI API 文件

以下官方 Microsoft Learn 頁面未標示個人作者，發布者為 Microsoft。僅列本方案真正會呼叫或必須遵守的 API：

12. “D3D11CreateDevice function”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-d3d11createdevice

13. “IDXGIFactory2::CreateSwapChainForHwnd method”
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgifactory2-createswapchainforhwnd

14. “For best performance, use DXGI flip model” 及 “DXGI flip model”
    https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/for-best-performance--use-dxgi-flip-model
    https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/dxgi-flip-model

15. “IDXGISwapChain::Present method” 及 “IDXGISwapChain::ResizeBuffers method”
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-present
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-resizebuffers

16. “ID3D11Device::CreateBuffer method” 及 “ID3D11Device::CreateInputLayout method”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createbuffer
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createinputlayout

17. “D3D11_INPUT_ELEMENT_DESC structure”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_input_element_desc

18. “ID3D11DeviceContext::Map method” 及 “How to: Use dynamic resources”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-map
    https://learn.microsoft.com/en-us/windows/win32/direct3d11/how-to--use-dynamic-resources

19. “ID3D11DeviceContext::IASetVertexBuffers method”、 “IASetIndexBuffer method” 及 “IASetInputLayout method”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-iasetvertexbuffers
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-iasetindexbuffer
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-iasetinputlayout

20. “ID3D11DeviceContext::DrawIndexedInstanced method”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-drawindexedinstanced

21. “ID3D11DeviceContext::OMSetRenderTargets method”、 “ClearRenderTargetView method” 及 “ClearDepthStencilView method”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-omsetrendertargets
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-clearrendertargetview
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-cleardepthstencilview

22. “D3D11_FEATURE_DATA_D3D11_OPTIONS structure”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_feature_data_d3d11_options

23. “D3DCompile function”
    https://learn.microsoft.com/en-us/windows/win32/api/d3dcompiler/nf-d3dcompiler-d3dcompile

24. “MsgWaitForMultipleObjectsEx function” 及 “QueryPerformanceCounter function”
    https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-msgwaitformultipleobjectsex
    https://learn.microsoft.com/en-us/windows/win32/api/profileapi/nf-profileapi-queryperformancecounter

25. “ID3D11Device::CreateTexture2D method”、“CreateDepthStencilView method” 及 “CreateRenderTargetView method”：
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createtexture2d
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createdepthstencilview
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createrendertargetview

26. “ID3D11Device::CreateRasterizerState method”、“CreateDepthStencilState method”、“CreateVertexShader method” 及 “CreatePixelShader method”：
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createrasterizerstate
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createdepthstencilstate
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createvertexshader
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createpixelshader

27. “ID3D11DeviceContext::VSSetShader method”、“PSSetShader method”、“VSSetConstantBuffers method” 及 “PSSetConstantBuffers method”：
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-vssetshader
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-pssetshader
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-vssetconstantbuffers
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-pssetconstantbuffers

28. “ID3D11DeviceContext::RSSetViewports method”、“RSSetState method”、“OMSetDepthStencilState method” 及 “UpdateSubresource method”：
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-rssetviewports
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-rssetstate
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-omsetdepthstencilstate
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-updatesubresource

29. “ID3D11DeviceContext::IASetPrimitiveTopology method” 及 “Draw method”：
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-iasetprimitivetopology
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-draw

30. “IDXGISwapChain::GetBuffer method”：
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-getbuffer

31. “D3D11_USAGE enumeration” 及 “D3D11_SUBRESOURCE_DATA structure”：
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_usage
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_subresource_data

32. “ID3D11Device::GetDeviceRemovedReason method”：
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-getdeviceremovedreason

### 15.4 專案內優化索引

33. “ID3D11DeviceContext::Unmap method”：
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-unmap

34. “IDXGIDevice::GetAdapter method” 及 “IDXGIObject::GetParent method”：
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgidevice-getadapter
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiobject-getparent

35. `einekuhmachtmuh/silk`, `native-d3d11-stable-0.0:docs/D3D_11_1_OPT_GUIDE`（repository documentation; no peer-review claim）。
    https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/docs/D3D_11_1_OPT_GUIDE
    用途：作為 D3D11.1 API/capability/Map/query/synchronization 的索引，不把 solver、hosiery、compute 或材質專屬內容搬到 GL_snack。

## 16. 最終建議

本次移植最重要的改變不是把 `glBegin(GL_POINTS)` 改成 D3D draw call，而是把資料模型和正確性重新建立：

- **碰撞：** 從不完整的轉角／多邊形啟發式，改成格點 occupancy。
- **記憶體：** 從固定 200 節、指標鏈結，改成與棋盤容量一致的固定 ring buffer。
- **遊戲規則：** berry 生成、尾端例外、成長及輸入轉向都有可測試的明確順序。
- **繪圖：** 從點精靈改成 instanced 3D cube；俯瞰視角只改變呈現，不改變碰撞。
- **低層級優化：** 固定資源、單次 WRITE_DISCARD instance upload、少量 draw、flip-model presentation；D3D11.1 optional feature 先查詢再決定，沒有 workload 的 GPU compute/UAV 路徑明確排除。
- **效能證據：** CPU、GPU 與 Present 分開量測；沒有同條件 baseline 不宣稱優化成功。
- **平台：** 把 Win32、Game Core、D3D11 Renderer 分離，所有 GPU/Win32 資源都集中清理。
- **部署：** 以 UCRT64 編譯，但在完全沒有 MSYS2 的 Windows 10/11 x64 環境驗證 DLL 依賴。

建議依 Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 實作，並依 11.1 的手寫檢查點逐步完成。不要先做複雜外觀，再回頭修碰撞；先使無 GPU 的遊戲核心測試全部通過，再接上 renderer。此專案的終點是外觀正確、低複雜度且可量測的 3D Snake，不是建立通用引擎或展示 D3D11.1 feature 清單。
