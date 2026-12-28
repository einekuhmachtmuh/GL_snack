# GL_snack：純 C11／D3D11.1 重寫規格（2-bit board map + turn-run chain）

> 文件狀態：供實作者逐階段手寫的設計規格，不是已完成的程式碼。
> 語言邊界：所有 `.c` translation units 均以 ISO C11 編譯；不使用 C++、STL、WRL、`ComPtr` 或 C++ member-call 語法。`.hlsl` 是獨立的 HLSL source，由 D3D shader compiler 編譯，不屬於 C translation unit。本文不代寫 `.c/.h`、HLSL 或 Makefile。
> 本次重寫基準：`main`，原文件 blob `ba56dff6ab99307df1166abc843fa1a769b7df41`；只修改本文件，不修改 `snake.c` 或其他程式檔。
> 遊戲範圍：保留原本貪吃蛇規則與外觀方向，改用 35 × 27 格點、3D cube 蛇身與 cube berry、俯瞰相機；不增加新玩法、物理模擬、ECS 或通用引擎架構。
> 建置目標：Windows 10/11 x64、MSYS2 UCRT64、MinGW-w64 GCC；D3D Feature Level 11_1 為預設要求，11_0 只作明確相容模式。
> 硬體分析基準：Intel Haswell HD Graphics 4400；Mesa i965/Crocus source 僅用於理解同代 Intel GPU driver 的工作分層，不代表 Windows D3D11 driver 的實作。

---

## 1. 核心決策

### 1.1 採用的資料模型

採用以下三層資料表示：

1. **Board map：每格 2 bits。** 唯一記錄格子目前是 EMPTY、SNAKE 或 BERRY，作為碰撞、berry 空格搜尋及狀態驗證的權威資料。
2. **Snake run chain：固定容量 circular array。** 只記錄蛇身路徑由 tail 到 head 的連續直線段，每段存方向與步數；它是 run-length encoded path，不是動態配置的 linked list。
3. **Renderer instance stream：由 GameState 展開產生。** 每個可見蛇節及 berry 各對應一個 cube instance；不把 GPU buffer 當成遊戲狀態。

此設計取代先前的「每節蛇身 Cell ring buffer + occupancy bitset」。不再同時保存完整蛇節座標陣列與另一份 turn-point chain，避免兩份路徑資料需要同步維護。

### 1.2 對構想的判斷

| 構想 | 判斷 | 最終用途 |
|---|---|---|
| 每格 2 bits，0/1/2 表示空格／蛇／berry | 可行 | 正式 Board map |
| 使用 C `unsigned x:2` bit-field | 不採用 | 改用 byte array + shift/mask，明確控制 layout |
| 蛇身只存轉彎點 | 可行，但需同時存每段方向與長度 | 以固定容量 run chain 表示完整路徑 |
| 以轉彎點數加速正式碰撞 | 不採用 | O(1) board lookup 已更直接；turn count 不可取代佔用判斷 |
| 依蛇身結構與時間 seed 自製 `srand` | 不採用 | 私有、可重現 PRNG；seed 與蛇身結構無關 |

### 1.3 為何 turn-run chain 不負責碰撞

蛇頭下一格是否被佔用，只需讀取 board map 的兩個 bit；這是固定次數的位元運算，時間複雜度 O(1)。若改成遍歷 turn chain，成本會隨目前直線段數增加，最壞可達 O(BOARD_CELLS)。

「簡單閉合正交迴路至少有四個頂點」是正確的幾何下界，但 run chain 中的段數不等於碰撞閉環的頂點數：候選碰撞格可能位於某個直線段中間，必須在該處切分路徑並計入新移動邊的轉角。因此不能只看 `run_count` 是否達到某個數字就略過 board lookup。

正式碰撞規則只有一個：查詢 `next_cell` 的 board state，並處理「不成長時可進入本 tick 將釋放的 tail cell」這個唯一例外。四頂點性質保留在說明與測試，不作為正式碰撞演算法。

### 1.4 Nginx bit-field 參考的適用範圍

Nginx 的 `ngx_http_core_module.h` 確實使用 `unsigned set:1`、`unsigned so_keepalive:2`、`unsigned gzip_disable_msie6:2` 等 bit-field 壓縮設定旗標。這證明 C bit-field 可用於特定 compiler/ABI 下的內部旗標；不代表它適合用來定義跨 compiler、可逐 byte 驗證的棋盤格式。

C bit-field 的 allocation unit、bit ordering、alignment 等並非可由程式可攜地指定。本專案目標是 MSYS2 UCRT64，但仍沒有理由讓核心資料 layout 依賴 bit-field ABI。故採用 `uint8_t board[(BOARD_CELLS+3)/4]`，自行定義每個 cell 的 bit offset。參考來源列於第 14 節。

---

## 2. 原始程式與遊戲規則

### 2.1 已確認的原始程式現況

原始 `snake.c` 是單一 Win32/OpenGL translation unit，混合 HWND、WGL、繪圖、timer、蛇身鏈結、berry、碰撞和輸入。蛇身原先使用固定陣列 `node snake[200]`，節點透過 `next/pre` 指標串接；它不是 heap linked list，但容量 200 沒有對應棋盤上限的證明。

原始遊戲棋盤是 35 × 27。蛇頭、蛇身和 berry 使用整數格點，繪圖再轉成 normalized coordinates。重寫保留格點規則，將呈現改為 3D，不將 3D mesh 或 depth buffer 用作碰撞資料。`README.md` 目前仍描述這個既有 OpenGL 版本及其 `-O3 -ffast-math` build flags；在 D3D11.1 重寫尚未實作前，README 和 `snake.c` 都維持現況。README 的舊 flags 不適用於本文件的 C11/D3D11.1 target；實際遷移程式時再同步更新 README/Makefile。

### 2.2 原始碰撞邏輯的問題

舊程式先算候選位置，再以 `turn > 2` 決定是否遍歷蛇身；但 `turn` 是鍵盤事件累加值，不是目前存活路徑的精確轉角數。同一個 timer tick 前收到多個方向事件時，計數和節點 `is_turn` 可能失去同步。更重要的是，舊程式比較的是目前 head 座標，不是候選的 `next_cell`，可能先提交重疊狀態。

重寫不得保留舊 `turn`／`is_turn` 作為碰撞控制。Board map 直接提供候選格的權威狀態。

### 2.3 Berry 與尾端規則

原始 `spawn_berry()` 只避開目前 head，沒有避開整條蛇；而且吃 berry 時在新 head 寫入前就產生下一顆 berry。新程式必須在移動與 board map 更新完成後才產生 berry，且只能選 EMPTY 格。

每次移動的尾端規則：

- 不成長：舊 tail 釋放一格；新 head 佔用 `next_cell`。
- 成長：tail 不移動；新 head 佔用 berry 原位置。
- 不成長且 `next_cell == old_tail`：允許進入，因為該格同一 tick 會釋放。
- 成長且 `next_cell` 已被蛇佔用：不允許；成長不釋放 tail。
- Board 沒有 EMPTY 格：設定 `GAME_WON`、`has_berry=0`，不得重抽至無限迴圈。

### 2.4 四頂點幾何前提的精確定位

一次合法的格點自撞，若新 head edge 與既有蛇身路徑構成簡單閉合正交迴路，該迴路至少有四個轉角。這是簡單閉合正交多邊形的必要幾何性質；它不代表「只需檢查四個頂點」，也不代表每次碰撞都只有四個頂點。

由於 board map 查詢已是 O(1)，沒有必要先數 turn chain 再決定是否查 map。若未來要做 Debug 幾何 cross-check，必須在碰撞候選點切開其所在 run，計算閉合路徑實際的轉角，並與 board map 結果比較；不得將此 Debug 路徑放入 Release collision path。

---

## 3. Board map：每格 2 bits

### 3.1 常數與狀態編碼

```c
enum {
    BOARD_W = 35,
    BOARD_H = 27,
    BOARD_CELLS = BOARD_W * BOARD_H,          /* 945 */
    BOARD_BITS_PER_CELL = 2,
    BOARD_CELLS_PER_BYTE = 4,
    BOARD_BYTES = (BOARD_CELLS + 3) / 4       /* 237 */
};

typedef enum CellState {
    CELL_EMPTY = 0,
    CELL_SNAKE = 1,
    CELL_BERRY = 2,
    CELL_INVALID = 3
} CellState;
```

每個 cell 使用 2 bits：

- `00`：EMPTY。
- `01`：SNAKE。
- `10`：BERRY。
- `11`：保留值；有效遊戲狀態不得出現。

`BOARD_CELLS=945`，總位元數為 1,890 bits，實際 byte storage 為 ceil(1890/8)=237 bytes。最後一個 byte 只有最低 2 bits 對應有效 cell 944；其餘 6 bits 必須保持 0。

### 3.2 Byte layout 與索引

Board index 固定採 row-major：

```c
index = (uint16_t)((uint16_t)cell.z * BOARD_W + cell.x);
byte_index = index >> 2;
shift = (index & 3u) * 2u;
mask = (uint8_t)(3u << shift);
```

同一個 byte 的 cell 順序由低位至高位：

| cell index within byte | bits |
|---:|---|
| 0 | 1:0 |
| 1 | 3:2 |
| 2 | 5:4 |
| 3 | 7:6 |

讀取語意：

```c
value = (board[byte_index] >> shift) & 3u;
```

寫入語意：

```c
board[byte_index] =
    (uint8_t)((board[byte_index] & (uint8_t)~mask)
            | ((uint8_t)value << shift));
```

上述只是介面與位元運算規格；實作者應將操作封裝成 `game_board_get` 和 `game_board_set`，不可在多個函式散佈手寫 mask。

### 3.3 Board map 函式契約

| 函式 | 可見性 | 介面 | 契約 |
|---|---|---|---|
| `game_cell_in_bounds` | private | `bool (Cell c)` | 檢查 x<35、z<27；Cell 使用 unsigned coordinate，無負座標 |
| `game_cell_index` | private | `uint16_t (Cell c)` | 只接受已通過 bounds check 的 Cell；回傳 z*35+x |
| `game_board_get` | private | `CellState (const GameState *g, Cell c)` | 讀取指定 cell 的 2-bit state；呼叫前須確定座標合法 |
| `game_board_set` | private | `void (GameState *g, Cell c, CellState state)` | 更新該 cell 的兩個 bits；只接受 EMPTY/SNAKE/BERRY |
| `game_board_clear_all` | private | `void (GameState *g)` | 清零全部 237 bytes；初始化／重設使用，不在每 tick 使用 |

不得對超出棋盤的 Cell 先轉成 unsigned index 再讀取。Bounds check 必須先於索引運算。

### 3.4 單一真實來源與不變量

Board map 同時表示蛇和 berry，不再另設 snake occupancy bitset。蛇路徑與 berry 座標是可供迭代／定位的輔助資料，但必須與 board map 一致。

每個有效 tick 後：

1. Board map 中 SNAKE cell 數量等於 `snake.length`。
2. `has_berry==1` 時恰有一個 BERRY cell，且與 `berry_cell` 相同。
3. `has_berry==0` 時不得有 BERRY cell。
4. 不存在 CELL_INVALID。
5. Board map 最後一個 byte 的高 6 bits 為 0。
6. 每個有效 cell 只能屬於 EMPTY、SNAKE、BERRY 其中一種狀態。

Game loop 與 renderer 都在同一個 host thread 讀寫 GameState；不使用 atomic bit operation。若未來把遊戲邏輯移到 worker thread，必須先設計 snapshot/ownership，不可只把 byte access 改成 volatile。

---

## 4. Snake turn-run chain

### 4.1 表示法：直線段，不保存每節座標

Snake path 由 tail 朝 head 表示成一串有序直線段。每段包含：

- direction：該段從上一個端點前進的方向；
- steps：該段包含的格點邊數，至少 1；
- 起點：tail cell 或上一段的終點；
- 終點：依方向走 steps 格後的 cell。

每段的起點不另外保存；沿 chain 展開即可得到所有蛇節。這是一種 run-length encoded path。實體儲存採固定容量 circular array，而不是 malloc/free linked list。

### 4.2 Direction 與 run code

```c
typedef enum Direction {
    DIR_UP = 0,
    DIR_RIGHT = 1,
    DIR_DOWN = 2,
    DIR_LEFT = 3
} Direction;

/* Direction mapping: UP decrements z; RIGHT increments x;
   DOWN increments z; LEFT decrements x.
   Check bounds before arithmetic; uint8_t coordinates must not wrap. */

enum {
    SNAKE_RUN_CAPACITY = BOARD_CELLS - 1, /* 944 */
    RUN_STEPS_MASK = 0x03FFu,             /* 10 bits */
    RUN_DIRECTION_SHIFT = 10,
    RUN_DIRECTION_MASK = 0x0C00u
};
```

每個 run 使用一個 `uint16_t`：

- bits 0..9：steps，合法值 1..944；
- bits 10..11：Direction，合法值 0..3；
- bits 12..15：保留，必須為 0。

```c
static uint16_t game_run_encode(Direction direction, uint16_t steps);
static Direction game_run_decode_direction(uint16_t code);
static uint16_t game_run_decode_steps(uint16_t code);
```

不要宣告 `unsigned direction:2; unsigned steps:10;` 作為儲存格式；以整數 shift/mask 定義 code，讓 layout 不依賴 C bit-field allocation rules。

### 4.3 Snake 與 GameState 結構

```c
typedef struct Cell {
    uint8_t x; /* 0..34 */
    uint8_t z; /* 0..26 */
} Cell;

typedef struct SnakePath {
    Cell head_cell;
    Cell tail_cell;
    uint16_t length;       /* cell count: 1..945 */
    uint16_t run_first;    /* oldest run slot */
    uint16_t run_count;    /* active run count */
    uint16_t run_code[SNAKE_RUN_CAPACITY];
} SnakePath;

typedef enum GameStatus {
    GAME_RUNNING,
    GAME_PAUSED,
    GAME_OVER,
    GAME_WON
} GameStatus;

typedef struct GameState {
    uint8_t board[BOARD_BYTES];
    SnakePath snake;
    Cell berry_cell;
    Direction direction;
    Direction pending_direction;
    uint8_t has_pending_direction;
    uint8_t has_berry;
    GameStatus status;
    uint32_t tick_interval_ms; /* original speed progression; initial 102 ms */
    uint32_t rng_state;
    uint64_t render_revision;
} GameState;
```

`Cell` 只使用 0..34、0..26，兩個 coordinate 均可由 uint8_t 表示。建置時以 `_Static_assert(sizeof(Cell)==2)` 檢查目標 ABI；不將此 struct 直接當 GPU vertex ABI。

`GameState` 是純 C 核心資料；`game.h` 不 include Windows、D3D11、DXGI 或 OpenGL headers。enum 的 C storage size 不屬於 GPU ABI；renderer 只將轉換後的 `uint32_t kind` 上傳。

初始狀態固定為 head=(17,12)、body=(17,13)、tail=(17,14)，方向 DIR_UP；tail→head 的 run chain 初始只有一段 DIR_UP、steps=2。這是將原始 `(pos_x,pos_y)` 映射為 `cell=(pos_x+17, 13-pos_y)` 的結果，保留原始 head=(0,1)、body=(0,0)、tail=(0,-1) 的相對位置。Board map 設定這三格為 CELL_SNAKE，再由 game_spawn_berry 選一個 EMPTY cell。tick_interval_ms=102、status=GAME_RUNNING、has_pending_direction=0。這個初始配置讓蛇位於 35×27 棋盤中央附近，且與原始三節直線蛇一致。

### 4.4 Circular run chain 的索引

- 最舊 run slot：`run_first`。
- 最新 run slot：`(run_first + run_count - 1) % SNAKE_RUN_CAPACITY`，前提是 `run_count>0`。
- 新 run slot：`(run_first + run_count) % SNAKE_RUN_CAPACITY`。
- 移除最舊 run：`run_first=(run_first+1)%SNAKE_RUN_CAPACITY`，並令 `run_count--`。
- `run_count==0` 時 `run_first` 可保留目前合法 index；不以 0 作為空狀態的唯一判斷。

有效路徑必須符合：

1. `1 <= snake.length <= BOARD_CELLS`。
2. `run_count <= snake.length - 1`。
3. 所有 active run 的 steps 均大於 0。
4. 所有 active run 的 reserved bits 為 0。
5. active run steps 總和恰等於 `snake.length - 1`。
6. 相鄰 run 的 direction 必須不同；由於禁止直接反向，相鄰 run 必為垂直轉向。
7. 由 `tail_cell` 依 oldest→newest 展開全部 run，最後一格必須等於 `head_cell`。
8. 展開路徑上的每個 cell 都在 board 內、互不重複，且 board map 對應 state 為 SNAKE。

### 4.5 Run chain 更新演算法

**Append head edge：**

1. 若 `run_count>0` 且最新 run direction 等於本次移動方向，將最新 run steps 加 1。
2. 否則在 circular array 尾端新增一個 steps=1 的 run。
3. 新增前驗證 `run_count < SNAKE_RUN_CAPACITY`；合法遊戲狀態下若此檢查失敗，視為 invariant failure，不可靜默覆寫 oldest run。

**Remove tail edge：**

1. 只有舊 snake length>1 時才可呼叫。
2. 讀取 oldest run 的 direction，將 `tail_cell` 沿該方向前進一格。
3. oldest run steps 減 1。
4. 若 steps 變成 0，移除 oldest run；否則將更新後 steps 寫回同一 slot。
5. 不得改變其他 run 的順序。

**特殊情形：length==1：**

目前沒有任何 run。普通移動時舊 tail/head cell 都被新位置取代；更新後 `head_cell==tail_cell==next_cell`，`length` 仍為 1，run_count 保持 0。不可把舊 head 到新 head 的邊留在 path，因為舊 head 已不再是蛇節。

**成長：**

tail 不動；只 append 一條從舊 head 到新 head 的 edge，length 加 1。

### 4.6 複雜度與儲存量

- 每次普通移動：tail run 減一、head run 增一或 append；時間 O(1)。
- 每次成長：head run 增一或 append；時間 O(1)。
- 每次碰撞：board lookup O(1)。
- renderer 需要完整蛇節位置時：展開 run chain O(length)，輸出每個 cell 一次。
- berry 生成：掃描 board 計算 EMPTY 數量，再選第 k 個 EMPTY；O(BOARD_CELLS)，只在吃 berry 後執行。

最壞 run array 為 944 × 2 = 1,888 bytes；board map 為 237 bytes；核心陣列合計 2,125 bytes，另加少量 metadata/padding。相較上一版 `Cell {int16_t x,z}` ring buffer（945×4=3,780 bytes）加 15×uint64_t occupancy（120 bytes），上一版固定陣列共 3,900 bytes；新方案固定資料約減少 45.5%。此比較只計資料陣列，不把 compiler-dependent struct padding 當作精確總 sizeof。

這個節省來自直線段壓縮；若蛇頻繁轉彎，run_count 可能接近 length-1，仍不會超過 944 個 run。不要宣稱 turn chain 在所有蛇形下都會大幅縮小；其最壞容量已明確配置。

---

## 5. Game core 函式契約

### 5.1 Public API

```c
void game_init(GameState *g, uint32_t seed);
void game_reset(GameState *g, uint32_t seed);
bool game_queue_direction(GameState *g, Direction direction);
void game_step(GameState *g);
uint16_t game_snake_copy_cells(const GameState *g,
                               Cell *out,
                               uint16_t capacity);
bool game_validate_invariants(const GameState *g);
```

| 函式 | 唯一責任 | 前置／後置條件 |
|---|---|---|
| `game_init` | 建立新局 | 只對未初始化物件呼叫；初始化 board、三節蛇、初始方向、berry、PRNG、status、revision |
| `game_reset` | 重開新局 | 保留舊 revision 作基礎，清除其餘狀態並在最後遞增 revision；不得令 revision 回到舊值 |
| `game_queue_direction` | 登記方向 | 不移動蛇；拒絕無效 enum、反方向與已有 pending input 時的覆寫 |
| `game_step` | 執行一個固定 simulation tick | 依 5.4 順序執行；死亡／勝利不得留下半更新路徑 |
| `game_snake_copy_cells` | 將 tail→head 展開到 caller buffer | capacity 不足或參數無效回傳 0；成功回傳 length；不修改 GameState |
| `game_validate_invariants` | Debug/Test 全量驗證 | 展開 run chain 並與 board map 對照；不修改 GameState |

### 5.2 Private helpers

| 函式 | 契約 |
|---|---|
| `game_cell_in_bounds` | 檢查 cell 座標 |
| `game_cell_index` | bounds check 後計算 row-major index |
| `game_board_clear_all` | 清零全部 BOARD_BYTES；只供 init/reset 使用 |
| `game_board_get` | 取得 2-bit cell state |
| `game_board_set` | 設定 2-bit cell state |
| `game_direction_opposite` | 回傳反方向 |
| `game_run_encode` | 前置條件 direction∈[0,3]、1<=steps<=944；回傳 `(direction<<10)|steps` |
| `game_run_decode_direction` | 前置條件 code 通過 run invariant；回傳 bits 10..11 |
| `game_run_decode_steps` | 前置條件 code 通過 run invariant；回傳 bits 0..9 |
| `game_cell_step` | 依 Direction 對 Cell 加減一格；檢查邊界後才寫入 out，越界回傳 false，不得讓 uint8_t wraparound |
| `game_run_append_head` | 將新 head edge 合併到最新 run 或新增 run |
| `game_run_remove_tail_edge` | tail 前進一格並縮短／移除 oldest run |
| `game_rng_next` | 推進私有 PRNG 並回傳 32-bit 值 |
| `game_rng_bounded` | 將 PRNG 值無 modulo bias 地映射至 [0,bound) |
| `game_spawn_berry` | 從 EMPTY cells 等機率選出一格；無空格回傳 false |
| `game_mark_render_changed` | revision 遞增並跳過保留值 0 |

Private declarations (all `static` in game.c):

```c
static bool game_cell_in_bounds(Cell c);
static uint16_t game_cell_index(Cell c);
static void game_board_clear_all(GameState *g);
static CellState game_board_get(const GameState *g, Cell c);
static void game_board_set(GameState *g, Cell c, CellState state);
static bool game_cell_step(Cell from, Direction direction, Cell *out);
static Direction game_direction_opposite(Direction direction);
static uint16_t game_run_encode(Direction direction, uint16_t steps);
static Direction game_run_decode_direction(uint16_t code);
static uint16_t game_run_decode_steps(uint16_t code);
static bool game_run_append_head(SnakePath *snake, Direction direction);
static bool game_run_remove_tail_edge(SnakePath *snake);
static uint32_t game_rng_next(GameState *g);
static uint32_t game_rng_bounded(GameState *g, uint32_t bound);
static bool game_spawn_berry(GameState *g);
static void game_mark_render_changed(GameState *g);
```


### 5.3 PRNG 與 seed 政策

不要使用全域 `srand()/rand()`：它會把 RNG state 放在 C runtime global state，讓測試、重播與其他模組互相影響。也不要把蛇的 turn count、run_count 或 path bytes 混入每次 random draw；蛇身形狀和遊戲狀態不是熵來源。

採用固定規格 xorshift32：

- state 是非零 uint32_t。
- 每次依序執行 `x ^= x << 13`、`x ^= x >> 17`、`x ^= x << 5`。
- `seed==0` 時替換為固定非零常數 `0x6D2B79F5`。
- unsigned 32-bit wraparound 是預期運算；不得改成 signed overflow。

xorshift32 的狀態循環包含所有非零 32-bit 值，不包含 0。為避免將它錯當成 2^32 個等機率輸出，bounded mapping 必須依 2^32-1 個可能值處理：

1. 取得 `r=game_rng_next(g)-1u`，其範圍是 0..UINT32_MAX-1。
2. 設 `domain=UINT32_MAX`。
3. 設 `limit=domain-(domain%bound)`。
4. 若 `r>=limit`，重抽；否則回傳 `r%bound`。

前置條件 `bound>0`。如此接受的整數數量是 bound 的整數倍，不會因直接 `r%bound` 產生 modulo bias。測試用固定 seed；互動遊戲 seed 由 host 提供。Win32 host 可在 game_init 前執行 QueryPerformanceCounter，並以 `uint64_t qpc_bits = (uint64_t)qpc.QuadPart`，再計算 `seed = (uint32_t)qpc_bits ^ (uint32_t)(qpc_bits >> 32) ^ (uint32_t)GetTickCount64()` 產生非密碼學 seed；這只用來初始化一次 PRNG，不是每次 spawn 的 random value。不得以 `seed % empty_count` 直接選 berry，因為這不是新的隨機抽樣，且仍可能有 modulo bias。

### 5.4 每 tick 唯一更新順序

`game_step` 必須依序執行：

1. 若 status 不是 GAME_RUNNING，立即返回。
2. 若有 pending direction，驗證不是目前方向的反方向；套用一次並清除 pending flag。
3. 由 head_cell 和 direction 計算 next_cell。
4. 若 next_cell 出界，設定 GAME_OVER，保留原 board/path，不做部分更新。
5. 讀取 `target_state=game_board_get(g,next_cell)`。若 state 為 CELL_INVALID，視為 state corruption，設定 GAME_OVER 並立即返回，不修改 board/path。
6. `will_grow = (target_state==CELL_BERRY)`。
7. 若 target_state==CELL_SNAKE，只有 `!will_grow && next_cell==tail_cell` 才允許；其餘 GAME_OVER 並立即返回。
8. 在修改任何路徑或 board state 前保存 `old_length=snake.length`；後續特殊分支都使用 old_length，不可使用已變更的 length 作判斷。
9. 若不是成長，先清除舊 tail cell 的 board state。若舊 length>1，執行 `game_run_remove_tail_edge`；若舊 length==1，將 tail 暫時視為新位置。
10. 將 next_cell 設為 CELL_SNAKE。
11. 若 old_length==1 且不成長，設定 tail_cell=head_cell=next_cell、run_count=0、length=1。否則 append head edge 並設定 head_cell=next_cell；成長時 length++，普通移動時 length 不變。
12. 若成長，且新 length<41 且 tick_interval_ms>28，將 tick_interval_ms 減 2（原版從 102 ms 起，每次成長逐步加速，到 length=40 時為 28 ms，之後維持 28 ms）。再於 board map 已更新後呼叫 game_spawn_berry。若無 EMPTY cell，設定 has_berry=0、GAME_WON。
13. 本 tick 的蛇身／berry 視覺資料變更完成後，只呼叫一次 game_mark_render_changed。
14. Debug/Test 呼叫 game_validate_invariants；Release 不要求每 tick 全盤掃描。

注意第 9～11 步的特殊分支：old_length==1 的普通移動沒有「舊路徑 edge」可縮短，也不應保留舊 head→new head 的 run，因為舊 head 已被移除。

### 5.5 方向輸入

- 方向固定為 UP、RIGHT、DOWN、LEFT。
- 禁止直接反方向。
- 每個 simulation tick 最多消耗一個 pending direction。
- pending slot 已有合法輸入時，後續 key event 不覆寫；採 first-valid-input-wins。
- GAME_OVER、GAME_WON 或 GAME_PAUSED 時不接受方向變更。
- Win32 callback 只呼叫 game_queue_direction，不直接改 SnakePath 或 Board map。

### 5.6 Berry selection

1. 掃描 index 0..944，計算 CELL_EMPTY 數量 empty_count。
2. empty_count==0：清除 has_berry，回傳 false。
3. 使用 game_rng_bounded(g, empty_count) 取得 k。
4. 再掃描 board，找到第 k 個 CELL_EMPTY cell，設為 CELL_BERRY 並更新 berry_cell/has_berry。
5. 不採用「隨機起點後找到第一個空格」作為正式等機率演算法，因為空格排列會影響機率。

### 5.7 render_revision

`render_revision` 是 CPU instance list 版本，不是 simulation tick counter。

- game_init 設為 1。
- 每次成功移動（包括成長）完成後遞增一次。
- game_reset 必須從舊 revision 遞增，不能歸零或固定回 1。
- 單純 pending direction、pause flag 或不改變畫面的 tick 不遞增。
- 64-bit wrap 到 0 時立即再加 1，0 保留為 invalid/uninitialized。
- Renderer 在 upload 成功後保存 uploaded revision；device/resource recreation 時另外清除 upload-valid flag。

---

## 6. Win32 host 與固定步長

### 6.1 App ownership

`App` 只定義在 `main_win32.c`，不得放進 game.h：

```c
typedef struct App {
    HINSTANCE instance;
    HWND hwnd;
    ATOM window_class_atom;
    GameState game;
    Renderer renderer;
    LARGE_INTEGER qpc_frequency;
    LARGE_INTEGER qpc_previous;
    uint64_t accumulator_qpc_ticks;
    UINT pending_width;
    UINT pending_height;
    int exit_code;
    bool close_requested;
    bool minimized;
    bool resize_pending;
    bool redraw_pending;
} App;
```

Window procedure 使用 `WM_NCCREATE` 的 `CREATESTRUCTW::lpCreateParams` 將 App pointer 存入 `GWLP_USERDATA`；後續以 GetWindowLongPtrW 取回。不得依賴全域 GameState 或 Renderer pointer。

### 6.2 Message loop 與 timing

使用 QueryPerformanceCounter/QueryPerformanceFrequency 作固定步長 accumulator；每次 loop 依目前 `game.tick_interval_ms` 計算 simulation interval，berry growth 更新該欄位後立即影響後續 tick schedule：

- 啟動時驗證 QPC frequency 大於 0；將 `LARGE_INTEGER.QuadPart` 先轉成 `uint64_t`，再做無號整數運算。
- `interval_qpc = (frequency / 1000) * tick_interval_ms + ((frequency % 1000) * tick_interval_ms) / 1000`；不以 `frequency * ms` 直接相乘，避免不必要的中間乘積溢位。每次 loop 重新依目前 tick interval 計算。
- 每次 message loop 讀取 QPC；確認新 counter 不小於前值後轉為 `uint64_t` 計算 elapsed ticks。累加前使用 `elapsed > UINT64_MAX - accumulator` 檢查，溢位時採 saturating add，而不是讓 accumulator wraparound。
- accumulator >= interval_qpc 時呼叫 `game_step` 並扣除該次 interval；每次執行後重新讀取 `game.tick_interval_ms`，不可沿用成長前的 interval。
- 設 `MAX_CATCH_UP_TICKS = 4`。單次 loop 達上限後若仍有完整 tick backlog，將 accumulator clamp 至 `interval_qpc - 1`，明確丟棄過期模擬時間，避免視窗拖曳／debugger 暫停後無限追趕；此策略會使遊戲時間在嚴重停頓時變慢，不補發大量移動。
- 每次成功 `game_step` 後，若 `render_revision` 改變，設定 `redraw_pending=true`。只在可見且 redraw pending 時 render；WM_PAINT、成功 resize、restore、restart 也會要求 redraw。遊戲沒有動畫，因此不為靜止畫面重複 Present。
- 不以 WM_TIMER 的到達時間作精確 simulation clock。
- 使用 `MsgWaitForMultipleObjectsEx`，timeout 以整數向上取整換算成毫秒，並飽和限制在 `INFINITE-1`；等待 message 或下一個 simulation tick，不可 busy-wait。
- 只有 `status==GAME_RUNNING` 才累積並執行 simulation tick；GAME_PAUSED、GAME_OVER、GAME_WON 時不排下一個 tick，只等待 Windows messages。pause/resume/restart 時重設 `qpc_previous` 並清零 accumulator，避免暫停或終局時間變成 catch-up ticks。
- 最小化時不 render、不 Map、不 Present；restore 後排程 redraw。

### 6.3 Window messages

| Message | 責任 |
|---|---|
| WM_NCCREATE | 綁定 App pointer |
| WM_SIZE | `wParam==SIZE_MINIMIZED` 時設 minimized；否則清 minimized、保存非零 client width/height 並設 resize_pending；不在 callback 內重建 DXGI resources |
| WM_KEYDOWN | 方向鍵交給 game_queue_direction；Space 在非終局狀態切換 GAME_RUNNING/GAME_PAUSED；R 在 GAME_OVER/GAME_WON 時 reset |
| WM_PAINT | BeginPaint/EndPaint；設定 `redraw_pending`；由主 loop 呼叫 renderer_render |
| WM_ERASEBKGND | 不呼叫 GDI 填背景，直接回傳 1；swap chain render 負責清畫面，避免 GDI／D3D 背景擦除閃爍 |
| WM_CLOSE | 設定 `close_requested=true` 並回傳 0；由主 loop 結束後統一 shutdown |
| WM_DESTROY | PostQuitMessage |
| WM_NCDESTROY | 清除 GWLP_USERDATA |

Space 只在第一次 key-down 生效；以 `lParam` bit 30 排除 auto-repeat，避免按住 Space 反覆切換狀態。切換為 GAME_PAUSED/GAME_RUNNING 時同步清零 accumulator 並重設 qpc_previous。R 成功 reset 後設定 `redraw_pending=true`。WM_SIZE 若為 SIZE_MINIMIZED 不要求 resize；其他情況只保存非零 client width/height 與 resize flag，非零尺寸 resize 由主 loop 執行。renderer_resize 成功後設定 redraw_pending=true；失敗則保留原始 HRESULT 並進入明確錯誤處理。

不得在 WndProc 內呼叫 game_step、Map、Draw、Present 或 ResizeBuffers。

### 6.4 App functions

| 函式 | 介面 | 契約 |
|---|---|---|
| app_init | bool(App*, HINSTANCE, int show_cmd) | 要求 App 初始為全零狀態；RegisterClassExW（WNDCLASSEXW.hbrBackground=NULL）、CreateWindowExW（以 lpParam 傳入 App）、取得 client rect、初始化 QPC/seed、game_init、renderer_init、ShowWindow；任一步驟失敗都走 app_shutdown |
| app_run | int(App*) | message-aware QPC loop；執行固定 simulation ticks、處理 pending resize、只在 redraw_pending 時呼叫 renderer_render；處理 WM_QUIT/close_requested |
| app_shutdown | void(App*) | idempotent；停止 loop、無條件呼叫可安全處理全零物件的 renderer_shutdown；僅在 hwnd!=NULL 時 DestroyWindow、僅在 window_class_atom!=0 時 UnregisterClassW，並清空欄位 |
| window_proc | static LRESULT CALLBACK(HWND, UINT, WPARAM, LPARAM) | 只轉交輸入、pause/restart、記錄 resize/close flags；不執行 simulation 或 GPU commands |
| wWinMain | int WINAPI(HINSTANCE, HINSTANCE, PWSTR, int) | 先宣告 `App app = {0};`，呼叫 app_init/app_run/app_shutdown，回傳 exit code |

Renderer 必須可在所有初始化階段安全清理：`App` 以 `{0}` 初始化，`Renderer` 所有 COM pointer 初值為 NULL；`renderer_shutdown` 若 context 非 NULL，先呼叫 `ID3D11DeviceContext_ClearState(context)` 解除 pipeline 對 render target／shader／buffer 等資源的 binding，再對每個非 NULL COM 欄位呼叫對應 `*_Release` macro，接著設回 NULL；不對 NULL pointer 呼叫 Release。清理後可處理全零 Renderer 並可重複呼叫。`app_shutdown` 先呼叫 renderer_shutdown，再於 `hwnd!=NULL` 時 DestroyWindow、於 `window_class_atom!=0` 時 UnregisterClassW；各欄位清零，確保任一初始化步驟失敗都不會漏掉已建立的資源。`app_shutdown` 不依賴 `renderer_initialized` flag，避免 renderer_init 中途失敗但 flag 尚未設為 true 時漏掉已建立的 COM resources。`renderer_init` 只可對全零 Renderer 呼叫一次；失敗後由 app_shutdown 清理。

---

## 7. D3D11.1 Renderer 規格

### 7.1 Feature Level 與 interface version

Feature Level 與 COM interface version 不同：

- D3D11CreateDevice 回傳實際 D3D_FEATURE_LEVEL、ID3D11Device、immediate context。
- 只有確定要呼叫 11.1-only methods 時才 QueryInterface 取得 ID3D11Device1/ID3D11DeviceContext1；目前 baseline 不呼叫這些 methods，因此不取得、不保存這兩個 interface。
- 不能因取得 Feature Level 11_1 就假定所有 optional 11.1 capability 都存在。
- 先查 D3D11_FEATURE_D3D11_OPTIONS；只記錄本專案實際可能用到的 flags。

### 7.2 Device creation

首選 hardware device。傳入固定 candidate list `{D3D_FEATURE_LEVEL_11_1, D3D_FEATURE_LEVEL_11_0}`，並檢查 `D3D11CreateDevice` 成功回傳的實際 feature level。成功回傳 11_0 時，只有明確啟用 compatibility mode 才接受；strict mode 必須釋放已建立資源並回報不支援。目標 OS 是 Windows 10/11，因此 `E_INVALIDARG` 不可被當成一般「硬體不支援 11_1」訊號，也不應無條件重試 11_0；Microsoft 文件指出此錯誤與 11.1 runtime 不存在等參數／runtime 條件有關。若日後擴大支援舊 runtime，須另設明確 OS/runtime 相容路徑，不得混入目前 Windows 10/11 路徑。

目前 renderer 的 resource creation、Map/Unmap、Draw、Present 與 CheckFeatureSupport 都使用 `ID3D11Device`／`ID3D11DeviceContext` 基礎介面，不需要 `ID3D11Device1`／`ID3D11DeviceContext1`，故 baseline 不做這兩項 QueryInterface。若日後經 profiling 決定採用某個 11.1-only method，才在該 feature path 中 QI、檢查對應 capability，並在失敗時回退至已定義的 base-interface path。Feature Level 11_0 compatibility mode 只放寬硬體 feature level；WARP 只能作 software diagnostic，不得記錄為硬體 11_1。

### 7.3 Swap chain 與 size resources

目標 Windows 10/11：

- IDXGIFactory2::CreateSwapChainForHwnd。
- 先由 `ID3D11Device` QueryInterface 取得 `IDXGIDevice`，再 `GetAdapter`，最後由 `IDXGIAdapter::GetParent` 取得與該 device 相同 adapter 關聯的 `IDXGIFactory2`；factory、adapter、dxgi device 都是函式內暫存 COM pointer，所有成功／失敗路徑都須 Release。不要把未驗證的全域 factory 假定為與 device 使用同一 adapter。
- `DXGI_SWAP_CHAIN_DESC1` 明確設定 client width/height、`BufferCount=2`、`Format=DXGI_FORMAT_R8G8B8A8_UNORM`、`BufferUsage=DXGI_USAGE_RENDER_TARGET_OUTPUT`、`SampleDesc.Count=1`、`SampleDesc.Quality=0`、`Scaling=DXGI_SCALING_STRETCH`、`SwapEffect=DXGI_SWAP_EFFECT_FLIP_DISCARD`、`AlphaMode=DXGI_ALPHA_MODE_UNSPECIFIED`、`Flags=0`。
- 初始 Present(1,0)。
- Flip-model Present 後下一 frame 重新綁定 back-buffer RTV；不可假定 OM binding 保留。
- WM_SIZE 的實際 ResizeBuffers 延後到主 loop。

Resize 順序：

1. width/height 任一為 0：標記 minimized，不 resize。
2. OMSetRenderTargets(0,NULL,NULL) 解除 back buffer binding。
3. Release 舊 RTV、DSV、depth texture 及所有 back-buffer references。
4. ResizeBuffers。
5. GetBuffer(0)、CreateRenderTargetView。
6. CreateTexture2D depth resource、CreateDepthStencilView。
7. 更新 viewport/projection，重新綁定 RTV/DSV。

一般 resize 不呼叫 ClearState；固定 cube geometry、shader、instance VB 不因 resize 重建。

### 7.4 Resource table

| Resource | Usage | 規格 |
|---|---|---|
| Cube VB/IB | IMMUTABLE | 初始化建立一次 |
| Board VB | IMMUTABLE | 初始化建立一次 |
| Instance VB | DYNAMIC + CPU_ACCESS_WRITE | 固定容量 945 × 16 bytes |
| Scene CB | DEFAULT | 144 bytes；只在相機／視覺參數變更時更新 |
| Back buffer | Swap chain-owned | resize 時重建 RTV |
| Depth texture/DSV | DEFAULT | resize 時重建 |

Instance VB 只在 render_revision 改變或 upload-valid=false 時 Map 一次、WRITE_DISCARD、copy 完整有效 instance list、Unmap 一次。版本相同時不 Map/Unmap；只有 redraw pending 才進入 render，且每次實際 render 都重新 draw，不能因 revision 相同而略過 back buffer 重繪。

Map 期間不呼叫 Draw、Present、GetData 或其他 immediate-context command。Map 失敗不得呼叫 Unmap，也不得拿舊 instance data 假裝代表新 GameState；保留舊 uploaded revision、回傳原始 HRESULT，由 host 決定重試或進入 device-lost 處理。只有 Map、copy、Unmap 全部成功後才更新 uploaded revision。所有 immediate-context calls 僅由 renderer-owning main thread 執行。

不使用 WRITE_NO_OVERWRITE append ring：本 workload 每次只有一個連續 instance batch，沒有多 producer append。D3D11.1 對 dynamic constant buffer／dynamic-buffer SRV 的 NO_OVERWRITE 擴展只有在查詢相應 capability 且真正需要時才使用；本專案沒有這個需求。也不使用 CopySubresourceRegion1 的 COPY_DISCARD/NO_OVERWRITE flags 取代 Map enum。

### 7.5 Geometry 與 instance ABI

Cube mesh：

- 24 vertices；每個 vertex 含 position float3 + normal float3。
- CubeVertex stride = 24 bytes；VB = 576 bytes。
- 36 indices，uint16_t；IB = 72 bytes。
- Cube face normals flat；不在 instance 間改變 pipeline state。

Board：

- 4 vertices triangle strip。
- 每 vertex position float3 + uv float2，stride=20 bytes；VB=80 bytes。
- Board draw：Draw(4,0)。

Instance：

- `CubeKind` 與 `CubeInstance` 的唯一 C 定義位於 7.9；不得在多個 header 重複宣告。
- stride 16 bytes；kind offset 12。
- slot 0：CubeVertex，per-vertex，stride 24。
- slot 1：CubeInstance，per-instance，stride 16，step rate 1。
- InputLayout：POSITION0 R32G32B32_FLOAT、NORMAL0 R32G32B32_FLOAT、INSTANCECENTER0 R32G32B32_FLOAT、INSTANCEKIND0 R32_UINT。
- instance count = snake.length + (has_berry ? 1 : 0)，永遠 <=945。
- 不使用 8-byte compact layout；省下約 7.5 KB upload 不值得增加第二套 ABI/format/coordinate conversion path。

### 7.5.1 World coordinates、board 與 camera

- 舊格點座標轉換：`cell.x = old_pos_x + 17`、`cell.z = 13 - old_pos_y`。Cell center 的 world mapping：x = cell.x - 17.0f；z = 13.0f - cell.z；y = 0.25f。由此原始 head/body/tail 的 world z 分別為 +1/0/-1，方向 UP 對應 world +Z。
- Board plane 位於 y=0，world bounds 為 x∈[-17.5,17.5]、z∈[-13.5,13.5]；棋盤尺寸比例固定 35:27。
- Snake/berry cube 的初始尺寸為 0.86 × 0.50 × 0.86 world units；cube center y=0.25，底面與 board plane 接觸，格與格之間保留約 0.14 unit 間距。
- Board 使用單一 4-vertex triangle strip；頂點順序固定為 A=(-17.5,0,+13.5)、B=(+17.5,0,+13.5)、C=(-17.5,0,-13.5)、D=(+17.5,0,-13.5)，對應 UV A=(0,0)、B=(35,0)、C=(0,27)、D=(35,27)，從 +Y 方向看時第一個三角形 winding 朝 +Y。Pixel shader 以 cell-periodic checker/grid 計算暗色棋盤，不逐格建立 geometry。
- Camera 使用 left-handed orthographic top-down view：eye=(0,24,0)、target=(0,0,0)、up=(0,0,1)；near/far 為 0.1/50；正規棋盤投影 width=38.5、height=29.7。viewport 以 letterbox 保持 board aspect 35:27，避免視窗比例改變時格子被拉伸。
- RasterizerState 使用 solid fill、back-face culling、FrontCounterClockwise=FALSE、DepthClipEnable=TRUE；cube 各面 index winding 必須從面外側看為 clockwise，與 D3D 預設 front-face convention 一致。
- Light 使用固定 normalized directional vector；CUBE_HEAD 使用原始灰色、CUBE_BODY 使用白色、CUBE_BERRY 使用紅色。第一版不加入 shadow map、texture 或 transparency。

### 7.6 Scene constant buffer

```c
typedef struct SceneConstants {
    float view_proj[16];
    float light_dir[4];
    float ambient[4];
    float diffuse[4];
    float body_color[4];
    float berry_color[4];
} SceneConstants;
```

- exactly 144 bytes。
- view_proj offset 0；light_dir 64；ambient 80；diffuse 96；body_color 112；berry_color 128。
- C 使用 sizeof/offsetof/_Static_assert。
- HLSL cbuffer b0 使用 row_major float4x4 view_proj，後接相同順序五個 float4。
- Row-vector convention：mul(float4(position,1), view_proj)。
- `body_color=(1,1,1,1)`、`berry_color=(1,0,0,1)`；head color 不增加 CB 欄位，由 Cube PS 對 CUBE_HEAD 使用固定 RGB=(0.588235,0.588235,0.588235)，以維持 144-byte CB。
- D3D11 constant buffer ByteWidth 為 16-byte multiple；144 bytes 合法。
- 不使用 D3D11.1 ConstantBufferOffsetting/SetConstantBuffers1：只有一個小型 CB，suballocation 沒有價值。

### 7.7 Shader contract

HLSL entrypoints：

| Pass | Entry | Profile | Inputs |
|---|---|---|---|
| Board VS | board_vs_main | vs_5_0 | POSITION0 float3, TEXCOORD0 float2 |
| Board PS | board_ps_main | ps_5_0 | board UV |
| Cube VS | cube_vs_main | vs_5_0 | POSITION0, NORMAL0, INSTANCECENTER0, INSTANCEKIND0 |
| Cube PS | cube_ps_main | ps_5_0 | SV_POSITION, world normal, nointerpolation kind |

Board PS 只做 checker/grid color（整體維持黑／近黑視覺，不引入紋理）；Cube PS 按 kind 選色：CUBE_HEAD 使用灰色常數、CUBE_BODY 使用 b0.body_color、CUBE_BERRY 使用 b0.berry_color，再套用 ambient + diffuse lighting。全部 opaque，alpha=1；不建立 SRV、SamplerState、BlendState 或 texture。

Cube VS 以 center 平移靜態 cube vertex，再乘 view_proj；normal 不需 inverse-transpose，因為不做 non-uniform scale/shear。保留原始配色：head 為 RGB=(0.588235,0.588235,0.588235)，body 為白色，berry 為紅色；Instance kind 區分 head/body/berry，因此不必增加 draw call 或 per-instance pipeline state。

### 7.8 每個 render frame 的呼叫順序

1. Host 完成本 frame 應執行的固定 simulation ticks。
2. renderer_render 收到 const GameState。
3. 若 revision 改變或 upload invalid，呼叫 game_snake_copy_cells 將 tail→head cells 展開，轉為 CubeInstance：除最後一節外全部設為 CUBE_BODY，最後一節設為 CUBE_HEAD（length==1 時唯一一節就是 head）；最後附加 CUBE_BERRY instance（若存在）。
4. 只有第 3 步判定需要上傳時，才對 instance VB Map(WRITE_DISCARD)、copy `instance_count × 16` bytes、Unmap；全部完成後才更新 uploaded revision。revision 未改變且 upload_valid 時，不 Map/Unmap。
5. OMSetRenderTargets；RSSetViewports；ClearRenderTargetView；ClearDepthStencilView。
6. Board pass：IASetInputLayout、IASetVertexBuffers、IASetPrimitiveTopology(TRIANGLESTRIP)、VSSetShader、PSSetShader、VS/PSSetConstantBuffers、RSSetState、OMSetDepthStencilState、Draw(4,0)。
7. Cube pass：IASetInputLayout、IASetVertexBuffers(slot0/slot1)、IASetIndexBuffer(R16_UINT)、IASetPrimitiveTopology(TRIANGLELIST)、VSSetShader、PSSetShader、VS/PSSetConstantBuffers、RSSetState、OMSetDepthStencilState。
8. DrawIndexedInstanced(36, instance_count, 0, 0, 0)。
9. Present(1,0)。
10. 若 renderer_render 成功（包括 Present 成功），host 才清除 `redraw_pending`。Map、資源建立／resize、Present 等回傳 HRESULT 的操作失敗時，保留 `redraw_pending` 並回傳原始 HRESULT；D3D11 Draw、Clear 與 pipeline-state 設定 methods 回傳 `void`，不可對它們檢查 HRESULT。若 Present 回傳 DXGI_ERROR_DEVICE_REMOVED/RESET，記錄原始 HRESULT，呼叫 GetDeviceRemovedReason；進入明確 device-lost shutdown/recreate path。

每個有效 frame 固定兩個 draw calls：Board 一次、cube instanced draw 一次。revision gate 只跳過 CPU instance expansion 和 GPU instance upload，不跳過 draw；flip-discard back buffer 不保證跨 Present 保留內容。

### 7.9 Renderer 結構與函式

`renderer_d3d11.h` 中的 vertex/instance CPU ABI：

```c
typedef struct CubeVertex {
    float position[3];
    float normal[3];
} CubeVertex; /* 24 bytes */

typedef struct BoardVertex {
    float position[3];
    float uv[2];
} BoardVertex; /* 20 bytes */

typedef enum CubeKind {
    CUBE_BODY = 1,
    CUBE_HEAD = 2,
    CUBE_BERRY = 3
} CubeKind;

typedef struct CubeInstance {
    float center[3];
    uint32_t kind;
} CubeInstance; /* 16 bytes */
```

以 `_Static_assert` 驗證 sizeof(CubeVertex)==24、sizeof(BoardVertex)==20、sizeof(CubeInstance)==16、offsetof(CubeInstance,kind)==12。GPU input layout 不直接使用 Cell、Direction 或 C enum。

`Renderer` 只定義在 renderer_d3d11.h，擁有全部 D3D COM pointers。欄位規格如下；實作者依這份欄位清單手寫，不增加通用 resource manager：

```c
typedef struct Renderer {
    ID3D11Device *device;
    ID3D11DeviceContext *context;
    IDXGISwapChain1 *swap_chain;

    ID3D11RenderTargetView *rtv;
    ID3D11Texture2D *depth_texture;
    ID3D11DepthStencilView *dsv;

    ID3D11Buffer *cube_vb;
    ID3D11Buffer *cube_ib;
    ID3D11Buffer *board_vb;
    ID3D11Buffer *instance_vb;
    ID3D11Buffer *scene_cb;

    ID3D11VertexShader *board_vs;
    ID3D11PixelShader *board_ps;
    ID3D11VertexShader *cube_vs;
    ID3D11PixelShader *cube_ps;
    ID3D11InputLayout *board_layout;
    ID3D11InputLayout *cube_layout;
    ID3D11RasterizerState *rasterizer_state;
    ID3D11DepthStencilState *depth_state;

    CubeInstance cpu_instances[BOARD_CELLS];
    UINT instance_count;
    UINT width;
    UINT height;
    D3D11_VIEWPORT viewport;
    D3D_FEATURE_LEVEL feature_level;
    uint64_t uploaded_render_revision;
    bool upload_valid;
} Renderer;
```

若需要記錄 adapter description，使用初始化時取得的 IDXGIAdapter::GetDesc 結果寫入 log；除非後續功能真的需要，不必把完整 DXGI_ADAPTER_DESC 當成 Renderer 永久欄位。

Renderer 不擁有 HWND/HDC；只在初始化時使用 HWND 建立 swap chain。App 不直接操作 COM pointers。

| 函式 | 介面 | 契約 |
|---|---|---|
| renderer_init | HRESULT(Renderer*, HWND, UINT, UINT, bool require_11_1) | device/swapchain/size resources/pipeline/geometry；失敗後可安全 shutdown |
| renderer_resize | HRESULT(Renderer*, UINT, UINT) | 只重建 size-dependent resources |
| renderer_render | HRESULT(Renderer*, const GameState*) | revision gate upload；每有效 frame draw + Present |
| renderer_shutdown | void(Renderer*) | 可重複呼叫；解除 binding、Release 所有 owned COM pointers、清 NULL |
| renderer_create_device | private HRESULT(Renderer*, bool) | D3D11CreateDevice、實際 feature level、adapter query |
| renderer_create_swap_chain | private HRESULT(Renderer*, HWND) | CreateSwapChainForHwnd |
| renderer_create_size_resources | private HRESULT(Renderer*, UINT, UINT) | RTV/depth/DSV/viewport |
| renderer_create_geometry | private HRESULT(Renderer*) | immutable VB/IB、dynamic instance VB |
| renderer_create_pipeline | private HRESULT(Renderer*) | D3DCompileFromFile、Create*Shader、InputLayout、states、CB |
| renderer_build_instances | private bool(Renderer*, const GameState*) | 展開路徑、填滿 staging array；不修改 GameState |
| renderer_upload_instances | private HRESULT(Renderer*) | 一次 WRITE_DISCARD Map/copy/Unmap |
| renderer_release_size_resources | private void(Renderer*) | 解除 back-buffer binding 並釋放 RTV/DSV/depth |

純 C COM 呼叫固定使用 MinGW-w64 headers 提供的 `COBJMACROS`：在第一次 include `d3d11.h`、`d3d11_1.h`、`dxgi*.h`、`d3dcompiler.h` 前定義 `COBJMACROS`，並以 `ID3D11Device_CreateBuffer(device, ...)`、`ID3D11DeviceContext_Map(context, (ID3D11Resource *)buffer, ...)`、`ID3D11DeviceContext_Unmap(context, (ID3D11Resource *)buffer, ...)`、`IDXGIFactory2_CreateSwapChainForHwnd(factory, (IUnknown *)device, ...)` 等 C macro 呼叫 vtable。`ID3D11Buffer *` 傳入要求 `ID3D11Resource *` 的參數時須明確 cast；`CreateSwapChainForHwnd` 的 device 參數同樣須轉成 `IUnknown *`。QueryInterface 使用對應 interface 的 `*_QueryInterface` macro，並明確傳入 IID 與 `(void **)&typed_pointer`，例如 `ID3D11Device_QueryInterface(device, &IID_IDXGIDevice, (void **)&dxgi_device)`；接著使用 `IDXGIDevice_GetAdapter(dxgi_device, &adapter)`、`IDXGIAdapter_GetParent(adapter, &IID_IDXGIFactory2, (void **)&factory)`。`ID3D11Device_CheckFeatureSupport(device, ...)`、所有 `ID3D11DeviceContext` methods、`IDXGISwapChain1_ResizeBuffers/Present` 也必須使用各自 interface 的 `COBJMACROS`，第一個參數傳入 interface pointer；不得依賴 `__uuidof`。Release 使用該 interface 的 `*_Release` macro。不得寫 C++ 的 `context->Map(...)` 或使用 `ComPtr`；本專案也不採 `IID_PPV_ARGS`，統一使用顯式 IID，避免隱含編譯器／UUID helper 需求。7.3/7.8 的 API 呼叫名稱是 D3D method 名稱；手寫 C 時須轉為 `ID3D11DeviceContext_OMSetRenderTargets(context, ...)`、`ID3D11DeviceContext_DrawIndexedInstanced(context, ...)`、`IDXGISwapChain1_Present(swap_chain, 1, 0)` 等宏形式，不可寫成 C++ member-call。普通 C struct 的 `p->field` 存取不受此限制。所有 HRESULT 都要保存並記錄，不可只轉成 bool。

---

## 8. Haswell HD Graphics 4400 與 Mesa 視角

### 8.1 硬體參照的界線

具體 SKU 參照 Intel Core i5-4200U：Intel 規格列出 HD Graphics 4400、Graphics Base Frequency 200 MHz、Graphics Max Dynamic Frequency 1.00 GHz、Device ID 0xA16。Intel 的 25.6 GB/s Max Memory Bandwidth 是平台記憶體規格，不是本程式可獨占的 GPU 頻寬，也不是實測 Map bandwidth。

Mesa PCI ID source 將 0x0A16 分類為 Haswell GT2。若實機不是 i5-4200U，先讀實際 PCI vendor/device ID、driver version、memory channel/type、BIOS shared memory 與 GPU frequency，再更新硬體假設。

### 8.2 從 D3D11 到 Haswell pipeline 的概念流程

這是 API 工作到硬體 stage 的概念映射，不是 Windows Intel driver 的公開內部契約：

| CPU / D3D11 工作 | Haswell 概念 stage | 本程式的工作 |
|---|---|---|
| game_step、board map lookup、run chain update | CPU-side | 所有碰撞與遊戲規則在 CPU 完成 |
| Map WRITE_DISCARD + memcpy + Unmap | driver-managed resource mapping | 只有 render_revision 改變時傳輸 instance list |
| IASetVertexBuffers/IndexBuffer + DrawIndexedInstanced | Command Streamer、VF | 取得 vertex/index/instance data，依 InputLayout 重組 |
| Cube VS | VS on EU | transform 24 cube vertices × instance count |
| primitive assembly / clipping | CLIP | 不需 Geometry Shader/Tessellation |
| triangle setup | SF | 建立 triangle rasterization parameters |
| rasterization / coverage | WM | 產生 pixel coverage |
| Cube/Board PS | PS on EU | checkerboard 或簡單 diffuse lighting |
| depth/color output | Pixel Backend | depth test/write 與 color output |
| Present | DXGI/WDDM/display scheduling | presentation/frame pacing，不等同 shader time |

Haswell PRM 的 stage 名稱包含 Command Streamer、Vertex Fetch、Vertex Shader、CLIP、SF、WM、Pixel Backend。這些單元由 driver 與 GPU 管理；GL_snack 只呼叫 D3D11 API，不自行發送 Intel hardware packets，也不自行配置 URB/L3/register allocation。

### 8.3 Mesa i965 與 Crocus 的使用界線

i965 和 Crocus 是不同 Mesa driver architecture：

- i965 是舊的 non-Gallium DRI driver；Mesa 21.3 後已從主線移除，後續 critical fixes 由 Amber branch 維護。
- Crocus 是 Gallium driver，面向 Intel Gen7 及更早硬體；Haswell Gen7.5 在 source 中有專用條件分支。
- 兩者都不是 Windows D3D11 UMD；source 只能幫助理解 driver 如何準備 vertex data、追蹤 dirty state、產生 command batch。
- 不將 Mesa helper 名稱寫成 GL_snack 的自訂函式，也不將 Mesa command packet layout 寫死在應用程式。

### 8.4 i965/Crocus draw-state 路徑與設計啟示

可從公開 source 核對的高層職責：

1. frontend 收到 draw request。
2. driver 準備 vertex inputs / shader inputs。
3. driver 追蹤 dirty pipeline/resource state。
4. 必要時產生或更新 hardware state packets。
5. draw command 與 state upload 被放入 driver-managed batch。
6. driver 將 batch 提交給 GPU。

Crocus source 的 `crocus_draw_vbo`、`crocus_simple_draw_vbo`、`crocus_upload_render_state` 可用來理解這個分層；i965 的 `brw_draw_prims`、`brw_prepare_vertices`、`genX_state_upload.c`、`brw_batch.c` 可作另一個不同架構的參照。

本專案只採用三個原則：固定 state/resource 可重用、state 只在變更時更新、draw submission 與 CPU data preparation 分離。不要複製 Mesa dirty-state framework；D3D11 runtime/Intel WDDM driver 負責其對應工作。

---

## 9. D3D11.1 workload-driven optimization

### 9.1 必須採用

- 一份 immutable cube VB/IB，所有蛇節與 berry 使用 instancing。
- 一份 board VB。
- 每 frame 固定兩個 draw calls。
- Board map 以 2-bit state 直接判斷碰撞，無 GPU collision。
- Snake path 以 run chain O(1) 更新；render 時一次展開。
- Instance VB 只有 revision 改變時 WRITE_DISCARD 一次。
- Flip-model swap chain；正常 Present(1,0)。
- 固定 simulation tick、QPC clock、message-aware wait。
- 所有 D3D COM resources 在 init 建立、resize 只重建 size resources、shutdown 統一 Release。

### 9.2 不採用或暫不採用

- 不使用 WRITE_NO_OVERWRITE append ring：只有單一連續 instance batch。
- 不使用 D3D11.1 constant-buffer suballocation/SetConstantBuffers1：只有一個 144-byte CB。
- 不使用 ClearView/DiscardView：沒有明確 profiling 證據顯示 full clear 成為瓶頸。
- 不使用 compute shader、UAV、atomics、groupshared、GPU collision/culling/indirect draw。
- 不使用 deferred context/command list：只有兩次 draw，record/execute overhead 與生命週期複雜度沒有已知收益。
- 不使用 Geometry Shader、Tessellation、texture/shadow map、多 pass、透明 blending。
- 不使用每 instance state change、每蛇節獨立 buffer/resource、每 frame COM allocation。
- 不為了「D3D11.1」而使用未查 capability 的 optional feature。

### 9.3 HD 4400 workload 判斷

945 個 instance 的最大 upload 是 15,120 bytes。Board geometry 80 bytes，cube VB 576 bytes，IB 72 bytes。這是很小的幾何與 upload workload；在未量測前，不應假定瓶頸是 EU occupancy、shader ALU、texture bandwidth、groupshared bank conflict 或 register pressure。

Present(1,0) 的同步與 DWM/display scheduling 可能主導使用者看到的 frame interval。GPU timestamp 量測 scene commands，不等於完整 frame latency、FPS 或 scanout latency。Board 覆蓋大部分 client area，若有 GPU cost，先檢查 pixel coverage 與實際解析度，不要加入材質/陰影系統。

### 9.4 Capability 與 profiling

以 `ID3D11Device_CheckFeatureSupport` 查詢 `D3D11_FEATURE_D3D11_OPTIONS` 的相關欄位。這個查詢使用 `ID3D11Device` base interface；只記錄 capability，不因 TRUE 就新增無用路徑。

CPU 使用 QPC 分開量測 game_step、run chain expansion、instance upload、draw submission、Present duration。GPU 使用 timestamp pair，必須位於同一 timestamp-disjoint interval；disjoint 或 frequency=0 的樣本丟棄。GetData 回傳 S_FALSE 時延後數 frame 再查，不 busy-wait、不每 frame Flush。

至少報告 median/P95、樣本數、warm-up、GPU/driver、解析度、vsync、build type。沒有可重現 baseline 前，不宣稱任何優化提升了 FPS。

---

## 10. C ABI、檔案配置與 build

### 10.1 檔案配置

```text
GL_snack/
├── README.md
├── TRAN_D3D11_1.md
├── Makefile
├── include/
│   ├── game.h
│   ├── math3d.h
│   └── renderer_d3d11.h
├── src/
│   ├── main_win32.c
│   ├── game.c
│   ├── math3d.c
│   └── renderer_d3d11.c
├── shaders/
│   └── snake.hlsl
└── tests/
    └── test_game.c
```

### 10.2 Header boundary

- game.h：只 include `<stdbool.h>`、`<stdint.h>`；定義 Cell、CellState、Direction、GameStatus、SnakePath、GameState 與 game public API。它不得 include Windows、DXGI 或 D3D headers。
- math3d.h：只 include `<stdbool.h>`；定義 Vec3、Mat4 與純數學 API，不依賴 Win32/D3D。
- 在第一次 include 任何 D3D／DXGI COM interface headers 前定義 `COBJMACROS`。renderer_d3d11.h include `<windows.h>`、`<d3d11_1.h>`、`<dxgi1_2.h>`、`<stdint.h>`、`<stdbool.h>`、`<stddef.h>`、game.h、math3d.h；定義 CubeVertex、BoardVertex、CubeInstance、SceneConstants、Renderer。
- main_win32.c：include windows.h、profileapi.h、game.h、renderer_d3d11.h；定義 App，不直接呼叫 COM methods。
- game.c：只 include game.h 與必要的標準 C headers（例如 `<string.h>`）；不得 include Windows、DXGI、D3D headers。
- math3d.c：include math3d.h、`<math.h>`；不依賴 Win32/D3D。
- renderer_d3d11.c：include renderer_d3d11.h、`<d3dcompiler.h>`、`<stddef.h>`、`<string.h>` 及實際使用的標準 C headers；所有 COM methods 均使用 COBJMACROS。
- test_game.c：只 include game.h 與測試所需標準 C headers；純遊戲核心測試不得連結或載入 D3D11。
- HLSL source 不 include 到 C translation unit；GCC 不編譯 `.hlsl`。

### 10.3 Math3d contract

```c
typedef struct Vec3 { float x, y, z; } Vec3;
typedef struct Mat4 { float m[16]; } Mat4;
```

函式介面固定如下：

```c
Vec3 math3d_add(Vec3 a, Vec3 b);
Vec3 math3d_sub(Vec3 a, Vec3 b);
float math3d_dot(Vec3 a, Vec3 b);
Vec3 math3d_cross(Vec3 a, Vec3 b);
bool math3d_normalize(Vec3 v, Vec3 *out);
Mat4 math3d_identity(void);
Mat4 math3d_mul(Mat4 a, Mat4 b);
bool math3d_look_at_lh(Vec3 eye, Vec3 target, Vec3 up, Mat4 *out);
bool math3d_ortho_lh(float width, float height, float near_z, float far_z, Mat4 *out);
```

- row-major storage。
- row-vector convention：clip = position * view * projection。
- HLSL 使用 row_major float4x4，mul(float4(position,1), matrix)。
- left-handed view/projection，D3D depth range [0,1]。
- `out==NULL`、零向量 normalize、look_at 平行 up/forward、輸入含 NaN/Inf、非法 near/far、非正 width/height 必須回傳 false，不產生 NaN/Inf。
- 不為無旋轉/無非均勻縮放的 cube 加入 general inverse-transpose matrix。

### 10.4 UCRT64 build

建置目標為 MSYS2 UCRT64 shell 內的 MinGW-w64 GCC；所有 `.c` 明確以 `-std=c11` 編譯，不可讓 GCC 以 C++ compiler 處理。一般 C flags 至少包含 `-std=c11 -Wall -Wextra -Wpedantic`；Debug 使用 `-O0 -g3`，Release 使用 `-O2 -DNDEBUG`。不要預設 `-ffast-math`，因為它會放寬浮點語意，對此 workload 沒有已證明收益。

Windows target macros 使用 `-D_WIN32_WINNT=0x0A00 -DUNICODE -D_UNICODE`。`wWinMain` 使用 `-municode` 選擇 Unicode CRT entry point，GUI subsystem 使用 `-mwindows`。依本專案實際呼叫連結 `-ld3d11 -ldxgi -ld3dcompiler -luuid -luser32 -lgdi32 -lm`；`-luuid` 用於連結 QueryInterface 所需的 IID symbols，`-lm` 用於 math3d 的標準數學函式。

純 C 遊戲測試必須能單獨編譯，例如 `gcc -std=c11 -Wall -Wextra -Wpedantic -Iinclude src/game.c tests/test_game.c -o test_game.exe`；該測試不得需要 Windows/D3D headers 或 D3D libraries。完整應用程式再連結 Win32/D3D11 libraries。Debug build 如設定 `D3D11_CREATE_DEVICE_DEBUG`，缺少對應 Debug Layer 時應明確回報啟動失敗，不得靜默移除 flag 後把該次執行記為 Debug Layer 測試。

Runtime shader compile 固定採用 `D3DCompileFromFile` 載入 `shaders/snake.hlsl`；shader path 以 executable directory 為基準，不依賴 process current working directory。若將來改成 build-time compile，須同時更新本節、Renderer init、輸出檔案配置及測試，不可把 runtime compile 與外部 compiler pipeline 當成兩套正式路徑。

「獨立於 MSYS2」表示 executable 不依賴 MSYS2 安裝目錄或 MSYS runtime DLL；不代表可脫離 Windows UCRT、D3D11、DXGI 等系統元件。以乾淨 Windows 10/11 測試 DLL dependencies。

---

## 11. 測試與驗收

### 11.1 Board map tests

- index 0、34、35、944 的 byte/shift 正確。
- 4 cells 共用一 byte 時，更新一格不得改變其他三格。
- 944 對應最後一 byte 的最低 2 bits；高 6 bits 永遠為 0。
- CELL_INVALID 不可被 game_board_set 寫入。
- 全空 board、全蛇 board、單一 berry、berry 與蛇不重疊。
- 隨機生成大量 board state，get(set(x)) 必須回傳 x；更新某一 cell 不得改變其他 index。

### 11.2 Run chain tests

- 初始直線三節：head=(17,12)、body=(17,13)、tail=(17,14)，length=3、run_count=1、steps sum=2；轉換後 world z 為 +1/0/-1。
- 同方向移動：最新 run steps +1，run_count 不變。
- 90° 轉向：新增 run，方向/步數正確。
- 連續兩次垂直轉向：run order 和 tail/head expansion 正確。
- tail run steps 從 1 減至 0：移除 oldest run，run_first wrap 正確。
- run_first/append slot 繞回陣列尾端。
- length==1 普通移動：head=tail=next_cell、run_count=0。
- 成長：tail 不動、length+1、append edge。
- 最壞 944 runs：不得越界或覆寫仍有效的 run。
- 展開所有 runs 後，第一格等於 tail、最後一格等於 head、cell count 等於 length。

### 11.3 Collision tests

- 四面牆碰撞。
- 下一格為身體中段：當 tick GAME_OVER，不修改 board/path。
- 下一格為 tail 且不成長：允許。
- 下一格為 tail 且成長：拒絕。
- 下一格為 berry：成長、tail 不移動。
- 至少四頂點的矩形閉環、六個或更多頂點的凹／折線閉環。
- 少於四頂點無法形成簡單閉合正交迴路的情況。
- 所有 collision case 同時檢查 Board map 與 run chain，不得只看畫面。

### 11.4 Differential / randomized tests

在 test_game.c 中另寫一個只供測試使用的簡單 reference model：使用完整 Cell ring buffer，不做 run compression。對相同固定 seed、方向序列逐 tick 執行 reference model 與正式 run-chain model，逐次比較：

- status、length、head/tail；
- 展開後的完整 tail→head cell sequence；
- 每個 board cell 的 state；
- berry coordinate/has_berry；
- collision tick 與 tail exception 結果。

使用固定 seed 隨機產生大量合法輸入序列；失敗時輸出 seed 和最短可重現的方向序列。這是驗證壓縮表示不改變遊戲規則的關鍵測試。

### 11.5 PRNG tests

- seed=0 的替換行為固定。
- 同 seed 必須產生相同序列。
- 不同 seed 不保證每次都不同，但測試樣本應能觀察到不同序列。
- bounded(bound) 對 bound=1、2、3、945 均不得越界。
- bounded mapping 必須使用 xorshift32 非零 domain 的 rejection formula；不得改回 rand()%bound。
- board 剩餘空格數為 n 時，選 k-th empty 的索引必須落在 0..n-1。

### 11.6 Math3d tests

- identity matrix、matrix multiplication、row-vector convention、look-at LH 與 orthographic LH projection 的已知輸入／輸出。
- eye==target、up 與 forward 平行、零向量 normalize、near/far 不合法、width/height 非正值均回傳 false，不產生 NaN/Inf。
- CPU matrix 排列與 HLSL `row_major`、`mul(row_vector, matrix)` 一致。

### 11.7 Renderer tests

- 實際 Feature Level、adapter description 有 log；若新增 11.1-only method，另測對應 interface QI 與 capability gate。
- strict 11_1 與 explicit 11_0 compatibility mode 行為正確。
- shader compile、CreateInputLayout、buffer creation 失敗均可安全 shutdown。
- instance count 不超過 945；stride、offset、semantic、format 與 HLSL signature 一致。head/body/berry 各自產生正確 CubeKind；head grey、body white、berry red。
- 每 frame 只有 Board Draw(4,0) 和 Cube DrawIndexedInstanced(36,count,0,0,0)；head/body/berry 顏色由 instance kind 選擇，不增加 draw call。
- revision 不變時 Map 次數為 0；revision 改變後下一次 render Map/Unmap 各一次。
- renderer/device recreate 使 upload_valid=false；resize 不重建 instance VB。
- minimize 不 Map/Draw/Present；restore 後重新綁定 RTV/DSV/viewport。
- Debug Layer/InfoQueue 無 invalid binding、resource hazard、buffer overrun 或 live object leak。
- resize 前釋放所有 back-buffer references；反覆 resize 不累積 COM objects。

### 11.8 完成條件

- 純 C game tests 全部通過，含 differential tests。
- UCRT64 Debug/Release 編譯成功。
- Windows 10/11 x64 實機建立 device、swap chain、shader、geometry 並正確呈現。
- 方向、碰撞、成長、berry、pause、restart、win/lose、resize、minimize/restore 正確。
- 無每 tick heap allocation、無每 frame COM allocation、無 per-snake-cube draw。
- DLL dependency scan 確認不依賴 MSYS2 runtime。
- Release profiling 有可重現 baseline；沒有實測就不宣稱性能提升。

---

## 12. 手寫實作順序

1. 手寫 game.h：Board constants、Cell、CellState、Direction、SnakePath、GameState、public API。
2. 手寫 board map helpers；先完成 2-bit packing/unpacking tests。
3. 手寫 run code encode/decode、circular append/remove、path expansion；完成 run chain tests。
4. 手寫 game_init/reset、direction queue、game_step、berry selection、PRNG；完成 collision tests。
5. 寫 test-only Cell ring reference model，完成 differential/randomized tests。
6. 手寫 math3d.h/.c，先測矩陣 convention。
7. 手寫 Win32 App、WndProc、QPC accumulator；先不建立 D3D。
8. 手寫 Renderer/device/swap chain/resize/cleanup；先畫一個靜態 cube。
9. 手寫 board/cube HLSL、InputLayout、Scene CB；驗證 shader compile 與 ABI。
10. 接上 game_snake_copy_cells、instance staging、revision-gated Map/Unmap、兩次 draw。
11. 最後才在 HD 4400 實機量測 CPU、GPU、Present pacing；依結果決定是否還需要其他 optimization。

每階段先完成該階段測試再進下一階段。若 run chain differential test 失敗，先修正資料結構，不得用 renderer workaround 掩蓋遊戲核心錯誤。

---

## 13. 明確禁止的設計退化

- 不以 C bit-field 作為 2-bit board 的外部儲存格式。
- 不同時保存完整蛇節 ring buffer 和 turn-run chain 作為兩份正式路徑資料。
- 不使用動態 malloc/free linked list；turn chain 實體為固定容量 circular array。
- 不用 turn count 略過 board map collision lookup。
- 不把四頂點幾何下界誤當作碰撞充分條件。
- 不用蛇身結構、turn count 或時間取模直接產生 berry index。
- 不用全域 srand/rand。
- 不把 GPU buffer、depth buffer 或 rendered pixels 當成遊戲碰撞資料。
- 不為每個蛇節建立獨立 mesh/resource/draw。
- 不因 FL11_1 支援某 optional feature 就加入 compute/UAV/deferred context。
- 不在 WM_* callback 中執行 game_step 或 D3D immediate-context work。
- 不以一次成功建立 device 推斷已取得 Feature Level 11_1。
- 不以單次 FPS、理論頻寬或指令數宣稱優化成功。

---

## 14. 參考資料與來源

以下為設計核對來源。Microsoft、Intel、Nginx、Mesa 文件是 API／硬體／source evidence，不是 peer-reviewed academic papers；本文件沒有提出需要用學術論文支持的普遍效能定律，也沒有複製任何非中文長段原文。

### 14.1 C bit-field 與 Nginx source

1. Nginx, `src/http/ngx_http_core_module.h`（GitHub repository source file；檔案標頭列出 Igor Sysoev 與 Nginx, Inc. copyright，未標示單一個人作者）。
   https://github.com/nginx/nginx/blob/master/src/http/ngx_http_core_module.h#L1461-L1484
   用途：核對 Nginx 在設定結構中使用 unsigned 1-bit/2-bit flags 的實例；僅作為 C bit-field 使用案例，不作為跨 ABI layout 保證。

2. cppreference.com, “Bit-fields” （作者未標示；C language reference）。
   https://en.cppreference.com/w/c/language/bit_field
   用途：bit-field 的允許型別、相鄰欄位配置及 implementation-defined/unspecified properties。

3. ISO/IEC JTC1/SC22/WG14, N3088, “Programming Languages — C” (C23 committee draft, 2023)。
   https://www.open-std.org/JTC1/SC22/WG14/www/docs/n3088.pdf
   用途：C23 draft 6.7.2.1 對 bit-field allocation unit、allocation order、alignment 的規範文字。這是 committee draft，不冒稱為已出版的 ISO final standard。

### 14.2 D3D11 / DXGI 官方 API

以下 Microsoft Learn 頁面未標示個人作者，發布者為 Microsoft：

4. “D3D11CreateDevice function”
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-d3d11createdevice

5. “Direct3D 11.1 Features”
   https://learn.microsoft.com/en-us/windows/win32/direct3d11/direct3d-11-1-features

6. “ID3D11Device1 interface” and “ID3D11DeviceContext1 interface”
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11_1/nn-d3d11_1-id3d11device1
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11_1/nn-d3d11_1-id3d11devicecontext1

7. “IDXGIFactory2::CreateSwapChainForHwnd method”
   https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgifactory2-createswapchainforhwnd

8. “For best performance, use DXGI flip model” and “DXGI flip model”
   https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/for-best-performance--use-dxgi-flip-model
   https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/dxgi-flip-model

9. “IDXGISwapChain::Present method” and “IDXGISwapChain::ResizeBuffers method”
   https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-present
   https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-resizebuffers

10. “ID3D11DeviceContext::Map method”, “D3D11_MAP enumeration” and “How to: Use dynamic resources”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-map
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_map
    https://learn.microsoft.com/en-us/windows/win32/direct3d11/how-to--use-dynamic-resources

11. “ID3D11Device::CreateBuffer method”, “ID3D11Device::CreateInputLayout method” and “D3D11_INPUT_ELEMENT_DESC structure”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createbuffer
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createinputlayout
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_input_element_desc

12. “ID3D11DeviceContext::DrawIndexedInstanced method”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-drawindexedinstanced

13. “D3D11_FEATURE_DATA_D3D11_OPTIONS structure”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_feature_data_d3d11_options

14. “D3DCompileFromFile function”
    https://learn.microsoft.com/en-us/windows/win32/api/d3dcompiler/nf-d3dcompiler-d3dcompilefromfile

15. “QueryPerformanceCounter function” and “MsgWaitForMultipleObjectsEx function”
    https://learn.microsoft.com/en-us/windows/win32/api/profileapi/nf-profileapi-queryperformancecounter
    https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-msgwaitformultipleobjectsex

16. “D3D11_QUERY enumeration”, “D3D11_QUERY_DATA_TIMESTAMP_DISJOINT structure” and “ID3D11DeviceContext::GetData method”
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_query
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_query_data_timestamp_disjoint
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-getdata

17. MinGW-w64 project headers `d3d11.h`, `d3d11_1.h` and `dxgi1_2.h`（MinGW-w64 project contributors；headers 未標示單一個人作者）。
    https://github.com/mingw-w64/mingw-w64/blob/master/mingw-w64-headers/include/d3d11.h
    https://github.com/mingw-w64/mingw-w64/blob/master/mingw-w64-headers/include/d3d11_1.h
    https://github.com/mingw-w64/mingw-w64/blob/master/mingw-w64-headers/include/dxgi1_2.h
    用途：核對 MinGW-w64 C interface、`COBJMACROS`、ID3D11Device／Context／Factory2 的 vtable macros。實際編譯前仍須以當前 MSYS2 UCRT64 套件內的 headers 為準。

### 14.3 Intel / Mesa

18. Intel Corporation, “Intel® Core™ i5-4200U Processor Specifications”
    https://www.intel.com/content/www/us/en/products/sku/75459/intel-core-i54200u-processor-3m-cache-up-to-2-60-ghz/specifications.html

19. Intel Corporation, “Intel Open Source Graphics Programmer’s Reference Manual (PRM) for the 2013 Intel® Core™ Processor Family; Volume 7: 3D Media GPGPU Engine (Haswell)”
    https://cdrdv2-public.intel.com/690973/intel-gfx-prm-osrc-hsw-3d-media-gpgpu-engine_0.pdf

20. Mesa Project, “Amber Branch”
    https://docs.mesa3d.org/amber.html

21. Mesa source, `include/pci_ids/i965_pci_ids.h`
    https://github.com/grate-driver/mesa/blob/master/include/pci_ids/i965_pci_ids.h

22. Mesa i965 source, `brw_draw.c`, `brw_draw_upload.c`, `genX_state_upload.c`, `gfx7_urb.c`, `brw_batch.c`
    https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/brw_draw.c
    https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/brw_draw_upload.c
    https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/genX_state_upload.c
    https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/gfx7_urb.c
    https://chromium.googlesource.com/chromiumos/third_party/mesa/+/master/src/mesa/drivers/dri/i965/brw_batch.c

23. Mesa Crocus source, `crocus_draw.c` and `crocus_state.c`
    https://cgit.freedesktop.org/mesa/mesa/tree/src/gallium/drivers/crocus/crocus_draw.c
    https://fossies.org/linux/mesa/src/gallium/drivers/crocus/crocus_state.c

### 14.4 本專案的 D3D11.1 optimization index

24. George Marsaglia, “Xorshift RNGs,” *Journal of Statistical Software*, 8(14), 1–6 (2003), DOI: 10.18637/jss.v008.i14。該期刊論文用於核對 xorshift RNG 家族與週期性質；JSS 官方作者說明明確列出 manuscript 與 software peer review；本文 bounded mapping 另依 32-bit nonzero state domain 推導。
    https://www.jstatsoft.org/article/view/v008i14
    DOI: https://doi.org/10.18637/jss.v008.i14
    JSS peer-review process: https://www.jstatsoft.org/authors

25. `einekuhmachtmuh/silk`, branch `native-d3d11-stable-0.0`, `docs/D3D_11_1_OPT_GUIDE`（專案文件；不是 peer-reviewed publication）。
    https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/docs/D3D_11_1_OPT_GUIDE
    用途：查核 D3D11.1 capability、Map/NO_OVERWRITE、timestamp query、synchronization 的 API 邊界。只採用與 GL_snack workload 相符的原則；不移植 Silk 專屬 solver、hosiery、compute 或材質流程。

---

## 15. 最終決策摘要

正式資料模型為 **2-bit Board map + fixed-capacity turn-run circular chain**。

- Board map 是碰撞與格子狀態的唯一真實來源。
- Run chain 只壓縮蛇身路徑，負責 O(1) 移動更新與 O(length) renderer 展開。
- 不用 C bit-field 定義 Board storage；使用 byte array + explicit shift/mask。
- 不用 turn count 取代碰撞查詢；四頂點只是幾何必要條件。
- 不用蛇身結構或時間取模當 RNG；使用私有、固定 seed 可重現的 xorshift32 與正確 bounded rejection sampling。
- Renderer 保留一個 cube mesh、一個 instance VB、兩次 draw/frame、revision-gated upload、flip-model presentation。
- 不加入 workload 無法證明值得的 D3D11.1 optional paths。

實作者應先完成 Board map tests、run chain tests 和 reference-model differential tests，再開始 Win32/D3D11。本文未宣稱任何程式已實作、編譯或經 HD 4400 實機驗證。
