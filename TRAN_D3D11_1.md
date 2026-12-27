# GL_snack → Direct3D 11.1 移植與重寫方案

> 狀態：設計方案，尚未實作遊戲重寫、編譯或實機測試。  
> 本次重新評估基準：`main`，起始 HEAD `a255b1f17cbd3909d4bc502d5f7732f93e4d6a58`；僅重新評估碰撞幾何前提與相關 CPU 資料結構，不變更 renderer 實作。  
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

本方案優先追求正確性、可驗證性、低配置數與可維護性；不以縮短程式碼或使用複雜幾何演算法作為優化目標。低層級優化採 workload-driven 原則：固定資源、批次提交、單次動態上傳、flip-model presentation 與可重現量測；不因 Feature Level 11_1 支援某功能就強行使用。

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
- Renderer：建立一次固定容量 GPU instance buffer；每幀以一次 WRITE_DISCARD Map/Unmap 更新完整 instance batch。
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
    uint8_t has_berry;
} GameState;
```

這是概念結構；實作時可調整欄位寬度，但所有欄位必須有明確初始化。若隨機數 seed 需要重現測試，請把 PRNG state 放在 GameState 內，使用簡單、明確、固定寬度的 PRNG；不要讓測試依賴 C runtime 的全域 `rand()` 狀態。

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
11. 最後檢查狀態不變量（至少在 Debug／測試版本）。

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
- restart 必須重新初始化 direction、pending direction、status、score、length、occupancy、berry 及計時資料。

不要再使用 `dir_x/dir_y` 的 0/1/2 位元編碼。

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

Window procedure 只做短操作：

- `WM_KEYDOWN/WM_KEYUP`：把按鍵轉成遊戲命令，不在此處移動蛇。
- `WM_SIZE`：記錄新 client size，若非最小化，通知 renderer resize。
- `WM_PAINT`：BeginPaint/EndPaint 配合一次 render 或標記需要 repaint；不可依賴下一次遊戲 tick 才恢復畫面。
- `WM_ERASEBKGND`：D3D renderer 接管整個 client area 時可抑制多餘 GDI 背景擦除，但必須確保第一次繪製會清除 render target。
- `WM_CLOSE`：先停止 loop、釋放 D3D resource 與 DC，再 DestroyWindow。
- `WM_DESTROY`：PostQuitMessage；不可在此之後才嘗試使用已失效 HWND 做正常資源清理。

建議有一個明確的 `AppShutdown()`，且可重複呼叫而不重複釋放。錯誤退出路徑與正常退出路徑都走同一個 cleanup。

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
2. 從 immediate context 解除 render target 綁定；必要時 `ClearState()`。
3. Release 舊 RTV、DSV、depth texture，以及所有持有 back buffer 的 reference。
4. 呼叫 `ResizeBuffers`。
5. 重新取得 back buffer、建立 RTV、depth texture、DSV。
6. 更新 viewport 和 projection aspect ratio。
7. 恢復 render target binding。

`ResizeBuffers` 前必須釋放 back buffer 的直接與間接 reference；只釋放 RTV 而仍把 back buffer 綁在 context 上，仍可能 resize 失敗。每一步檢查 HRESULT。

### 6.5 D3D11 resource 配置策略與 CPU→GPU 更新路徑

本遊戲每幀只有一個 cube mesh、一個最多 945 筆的 instance stream，以及少量 camera／lighting constants。優化目標是固定資源生命週期、減少每幀更新與避免 CPU/GPU 同步，而不是使用所有 D3D11.1 新功能。

| Resource | Usage / CPU access | 建立與更新政策 |
|---|---|---|
| Cube vertex/index buffer | IMMUTABLE / 無 | 初始化建立一次；每幀不更新 |
| Board/grid geometry | IMMUTABLE / 無 | 靜態幾何一次提交；不逐格建立 resource |
| Instance buffer | DYNAMIC / CPU_ACCESS_WRITE | 固定容量 945；每幀至多 Map 一次、WRITE_DISCARD、寫完整 instance stream、Unmap 一次 |
| Camera/scene constant buffer | DEFAULT 或 DYNAMIC | 只在 camera、resize 或場景常數變動時更新；以量測比較 UpdateSubresource 與 WRITE_DISCARD |
| Back buffer | Swap chain 管理 | resize 時重建 view |
| Depth texture/DSV | DEFAULT / 無 | resize 時重建；不作 CPU readback |

Instance stream 的主要路徑：

1. 從 GameState ring buffer 順序輸出蛇節，再附加 berry（若存在）。
2. instance count = snake.length + (has_berry ? 1 : 0)，必須 <= BOARD_CELLS。
3. 驗證 count 後 Map dynamic instance buffer，以 D3D11_MAP_WRITE_DISCARD 一次寫入所有有效 instances，Unmap 後才提交 draw。
4. Map 期間不呼叫 Draw、Present、GetData 或其他 GPU command。
5. Map 失敗或 count 越界時，不得使用未初始化或上一幀的部分資料繼續繪製。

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

Cube mesh 每個面使用獨立法線，24 vertices、36 indices；VB/IB 建立一次並保持 IMMUTABLE。一次 DrawIndexedInstanced(36, instanceCount, 0, 0, 0) 提交所有 cube。

簡單、容易驗證的 baseline instance layout：

    typedef struct CubeInstance {
        float center[3];
        uint32_t kind; /* SNAKE 或 BERRY */
    } CubeInstance;

這是 16-byte stride。蛇節與 berry 的中心由 CPU 轉換成世界座標；shader 依 kind 選擇固定尺寸與顏色。這個 layout 不需要每筆重複傳送 scale[3] 和 color[4]，因為蛇節統一尺寸／顏色，berry 也只有一種尺寸／顏色。

可量測的 compact layout 候選：

    typedef struct CubeCellInstance {
        uint16_t x;
        uint16_t z;
        uint32_t kind;
    } CubeCellInstance;

此 layout 為 8 bytes；InputLayout 使用 DXGI_FORMAT_R16G16_UINT 與 DXGI_FORMAT_R32_UINT，VS 將整數格點轉成 XZ world position。它可把 instance upload bytes 減半，但會把格點轉換工作移到 VS。由於每幀最多 945 instances，兩種 layout 的絕對成本都很低；先以 16-byte baseline 保持程式簡單，再用 CPU frame time、Map 時間、GPU timestamp 與 frame capture 比較。不可僅憑資料較小就宣稱整體更快。

兩種 layout 均須：
- 以 _Static_assert(sizeof(...)) 及 offsetof 固定 C ABI。
- instanceCount 不可超過 BOARD_CELLS；berry 與蛇節合計最多 945。
- instance buffer capacity 依 byte stride 計算，建立時做乘法溢位檢查。
- kind 必須是明確 enum；不可用浮點顏色值作未定義的 tag。
- InputLayout semantic、format、slot、offset、classification、step rate 必須與 HLSL input signature 一致。
- 只在 CPU 將 GameState 映射到 GPU instance array；renderer 不可修改 GameState。

Board plane/grid geometry 是靜態資料，獨立一個 draw 或與 cube draw 分開皆可；先用一個靜態 board draw 加一個 instanced cube draw，不要把 945 格棋盤線條做成每格獨立物件。

### 7.4 Shader 與光照

先採用最簡化的 VS/PS：

- VS：將 cube vertex 乘上由 instance kind 決定的固定 scale，再平移到 instance center；再乘 view-projection matrix；將法線轉到需要的座標系。若採 8-byte compact layout，VS 先將 uint 格點座標轉成 world center。
- PS：以 instance kind 選擇固定的 snake／berry 顏色，乘上一個 ambient + directional diffuse lighting。
- 不需要 texture、normal map、shadow map、geometry shader、tessellation 或 deferred rendering。
- 啟用 depth test；初期不必啟用 blending。
- Snake 全部 instance 使用同一色，避免 shader 按 head/body 分別著色。

矩陣的 row/column-major 與 `mul(vector, matrix)`／`mul(matrix, vector)` 慣例必須在 `math3d.h` 和 HLSL 中統一。不要同時在 CPU 和 shader 各自轉置矩陣。請用已知點（棋盤中心、四角、camera target）測試投影正確性。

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
4. Dynamic upload：一幀一個連續 instance batch，Map WRITE_DISCARD 一次、寫入有效資料、Unmap 一次；不做多次小 Map。
5. Static data：immutable cube/board geometry、固定 pipeline state、固定 shader；不把不變資料反覆上傳。
6. Presentation：Windows 10/11 使用 flip-model swap chain，初始雙 buffer、Present(1, 0)；不使用 GDI/OpenGL 混合繪製同一 HWND。
7. Frame pacing：QPC fixed-step simulation 與 render/present 分離；以訊息等待或 frame-latency waitable object 避免無限 PeekMessage 空轉。waitable object 僅在正確設定 swap-chain flag 並取得 handle 後使用；不得將它與 game tick 時鐘混為一談。
8. CPU/GPU ownership：immediate context 只由 renderer-owning thread 呼叫；不讓多個 worker 同時操作 immediate context。
9. Build：Release 使用合理 GCC optimization（例如 -O2 或經比較的 -O3）；不把 -ffast-math 當預設，因其可能改變浮點語意，且此遊戲沒有需要放寬 IEEE 行為的熱點。

### 10.3 有條件採用的優化

| 技術 | 本方案決策 | 啟用條件／風險 |
|---|---|---|
| 8-byte compact instance | 候選，不先取代 16-byte baseline | 量測 upload/CPU/GPU；VS 格點轉換不可成為新瓶頸 |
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
- CPU render submission：instance generation、Map/copy/Unmap、state binding、draw submission 分開計時。
- GPU pass：以 D3D11_QUERY_TIMESTAMP pair 包住 scene draw，並放在同一 D3D11_QUERY_TIMESTAMP_DISJOINT interval；用 Frequency 換算。Disjoint == TRUE 或 Frequency == 0 的樣本丟棄。
- Query readback：用 query ring 延遲數個 frame 呼叫 GetData；S_FALSE 表示尚未 ready，保留 slot；禁止 busy-loop，也不要為取得 timing 每次呼叫 Flush。
- Present/frame pacing：單獨記錄 CPU Present duration、frame interval、vsync 設定與視窗狀態。GPU scene duration 不等於整體 frame time/FPS。
- 正確性：比較畫面、instance count、蛇節順序、berry 位置；優化不得改變 deterministic game-state trace。

結果至少報告 median/P95、樣本數、warm-up、GPU/driver、解析度、vsync、build type。若差異落在量測雜訊內，保留較簡單的實作。不得只以理論頻寬、指令數或單次 FPS 宣稱提升。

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
- 先採 16-byte instance baseline；8-byte grid-coordinate layout 僅作量測候選。
- 每幀只 Map WRITE_DISCARD 一次，寫入所有蛇節與 berry，再一次 Unmap。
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

## 15. 最終建議

本次移植最重要的改變不是把 `glBegin(GL_POINTS)` 改成 D3D draw call，而是把資料模型和正確性重新建立：

- **碰撞：** 從不完整的轉角／多邊形啟發式，改成格點 occupancy。
- **記憶體：** 從固定 200 節、指標鏈結，改成與棋盤容量一致的固定 ring buffer。
- **遊戲規則：** berry 生成、尾端例外、成長及輸入轉向都有可測試的明確順序。
- **繪圖：** 從點精靈改成 instanced 3D cube；俯瞰視角只改變呈現，不改變碰撞。
- **低層級優化：** 固定資源、單次 WRITE_DISCARD instance upload、少量 draw、flip-model presentation；D3D11.1 optional feature 先查詢再決定，沒有 workload 的 GPU compute/UAV 路徑明確排除。
- **效能證據：** CPU、GPU 與 Present 分開量測；沒有同條件 baseline 不宣稱優化成功。
- **平台：** 把 Win32、Game Core、D3D11 Renderer 分離，所有 GPU/Win32 資源都集中清理。
- **部署：** 以 UCRT64 編譯，但在完全沒有 MSYS2 的 Windows 10/11 x64 環境驗證 DLL 依賴。

建議依 Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 實作。特別不要先做複雜的 3D 外觀，再回頭修碰撞；應先使無 GPU 的遊戲核心測試全部通過，再接上 renderer。
