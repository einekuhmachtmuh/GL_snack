# GL_snack：D3D11.1+／純 C11 全新重寫規格

> 文件用途：供實作者從空白專案開始手寫的設計與驗收規格，不是已實作程式碼或測試報告。
> 設計前提：不以 repo 中的舊 C 原始碼作為新架構、資料結構或演算法依據。遊戲行為、座標、資料格式、API 邊界與測試均在本文重新定義。
> 固定平台：Windows 10/11 x64、MSYS2 UCRT64、MinGW-w64 GCC、ISO C11、Direct3D 11.1 runtime/API；預設要求 Feature Level 11_1。明確相容模式可接受 Feature Level 11_0，但仍要求 D3D11.1 runtime/interface。
> 不做的事：不使用 C++、STL、WRL、ComPtr、C++ member-call 語法、OpenGL、ECS、物理引擎、Compute Shader、UAV、deferred context 或通用 renderer framework。
> 本文件只修改設計文件。舊 `snake.c` 與 `README.md` 不屬於新實作規格，也不在本次改寫範圍內。

---

## 1. 設計摘要與不可變決策

### 1.1 目標遊戲

- 2D 格點遊戲規則，3D cube 呈現。
- 棋盤固定為 35 × 27，總格數 945；允許矩形比例，不要求正方形或 2 的冪次。
- 蛇身、berry、碰撞與勝負判定全部由 CPU 遊戲核心決定。
- GPU 只負責顯示 board 與 cube instances；不得反向讀取畫面/depth buffer 判斷遊戲狀態。
- 同一個 immutable cube mesh 透過 instancing 繪製所有蛇節與 berry。
- 每次實際 render 固定兩個 draw calls：board 一次、cube instanced draw 一次。
- 固定 simulation tick；Windows message callback 不執行 game tick 或 D3D immediate-context commands。

### 1.2 最終資料模型

採用單一 **16-bit-per-cell board**，不再保存獨立的 2-bit occupancy map 或 Cell ring。每格是一個 uint16_t：

| Bits | 欄位 | 意義 |
|---|---|---|
| 0 | SNAKE | 此格是否被蛇佔據 |
| 1 | BERRY | 此格是否被 berry 佔據 |
| 2..15 | NEXT | 蛇鏈下一格的零起算 board index；0x3FFF 表示 unset，其餘值直接表示 index |

蛇鏈方向固定為 **tail → … → head**。每個非 head 蛇節的 NEXT 直接儲存下一個更靠近 head 的零起算 board index；head 的 NEXT=0x3FFF（unset）。GameState.head_index 與 tail_index 保存實際零起算 board index。

這讓 occupancy、berry 與蛇身拓撲共用同一個 16-bit cell。蛇節座標不另存 ring；遍歷時從 tail index 沿 NEXT 解碼至 head。一般移動只需更新尾端/頭端少數 cell words。

### 1.3 16-bit cell layout 與 board 容量

```c
enum {
    BOARD_W = 35,
    BOARD_H = 27,
    BOARD_CELLS = BOARD_W * BOARD_H,
    BOARD_CELL_BYTES = 2,
    CELL_SNAKE_MASK = 0x0001u,
    CELL_BERRY_MASK = 0x0002u,
    CELL_NEXT_SHIFT = 2u,
    CELL_NEXT_MASK = 0xFFFCu,
    CELL_INDEX_UNSET = 0x3FFFu
};
_Static_assert(BOARD_W > 0 && BOARD_H > 0, "board dimensions must be positive");
_Static_assert(BOARD_CELLS <= CELL_INDEX_UNSET, "board cell count exceeds 14-bit index capacity");
_Static_assert(BOARD_W <= 256 && BOARD_H <= 256, "Cell coordinates must fit uint8_t");
```

NEXT 欄位可表示 14-bit 數值 0..16383；0x3FFF（16383）專用作 unset，因此有效 board index 為 0..16382。BOARD_CELLS 最大為 2^14-1 = 16383，不能設為 16384。編譯期 _Static_assert 強制此上限；berry_index 使用相同的 0x3FFF unset sentinel。

座標仍可用 2-byte Cell 作為 API/renderer 暫存型別，但它不是第二份蛇身儲存結構：

```c
typedef struct Cell { uint8_t x; uint8_t z; } Cell;
```

_Static_assert(sizeof(uint16_t) == 2, "board cell must be 16 bits");

Board 佔 BOARD_CELLS * sizeof(uint16_t) bytes；目前 35 × 27 = 945 格，故為 1,890 bytes。Board index 使用 row-major：index = z * BOARD_W + x。

## 2. Board cell encoding 與 helper 契約

### 2.1 16-bit word 格式

```c
typedef struct GameState GameState;
typedef uint16_t BoardCell;
#define BOARD_CELL_SNAKE_MASK ((uint16_t)0x0001u)
#define BOARD_CELL_BERRY_MASK ((uint16_t)0x0002u)
#define BOARD_CELL_NEXT_SHIFT 2u
#define BOARD_CELL_NEXT_MASK  ((uint16_t)0xFFFCu)
#define BOARD_INDEX_UNSET      ((uint16_t)CELL_INDEX_UNSET)
#define BOARD_CELL_NEXT_UNSET  ((uint16_t)(BOARD_INDEX_UNSET << BOARD_CELL_NEXT_SHIFT))
```

- bit 0 是 SNAKE flag；bit 1 是 BERRY flag。
- (word & BOARD_CELL_NEXT_MASK) >> BOARD_CELL_NEXT_SHIFT 是 NEXT index。
- NEXT=0x3FFF 表示 unset；其他值就是實際零起算 board index，不做 +1/-1 轉換。
- 有效狀態不可同時設定 SNAKE 與 BERRY。
- 非蛇格的 NEXT 必須為 BOARD_INDEX_UNSET；head 的 NEXT 也必須為 BOARD_INDEX_UNSET。
- 每個空格都必須初始化為 BOARD_CELL_NEXT_UNSET（即 0xFFFC），不可把全零 word 當作空格；全零 NEXT 代表蛇鏈指向 board[0]。
- 設定 NEXT 前必須確認 next_index < BOARD_CELLS 且 next_index != BOARD_INDEX_UNSET。BOARD_CELLS <= 16383 保證 sentinel 不會是合法 index。berry_index 同樣直接存 index，無 berry 時設為 BOARD_INDEX_UNSET；BERRY flag 與 berry_index 必須互相一致。

### 2.2 Index 與 NEXT helpers

```c
static bool game_cell_in_bounds(Cell c);
static uint16_t game_cell_index(Cell c);
static Cell game_index_to_cell(uint16_t index);
static uint16_t game_cell_next_decode(uint16_t word);
static uint16_t game_cell_next_encode(uint16_t next_index);
static bool game_cell_is_snake(uint16_t word);
static bool game_cell_is_berry(uint16_t word);
static void game_board_clear(GameState *g);
```

NEXT decode 回傳欄位原值；回傳 BOARD_INDEX_UNSET 即表示無 link。encode 要求 next_index < BOARD_CELLS 且不等於 sentinel，回傳 next_index << BOARD_CELL_NEXT_SHIFT。game_board_clear 必須逐格寫入 BOARD_CELL_NEXT_UNSET，不能只 memset(board, 0, ...)。所有 helper 封裝在 game.c。座標未通過 bounds check 前，不得計算 index 或讀寫 board。更新 flags 時必須保留其他有效欄位；清除蛇尾時同時清除 SNAKE 並將 NEXT 設為 sentinel，不能留下 stale link。

## 3. Snake linked chain stored in board cells

### 3.1 Chain order 與 index

蛇鏈由 tail 指向 head。每個非 head 蛇節的 NEXT 欄位直接儲存下一個蛇節的零起算 index；tail 的 NEXT 指向第二節，head 的 NEXT 為 BOARD_INDEX_UNSET。GameState 保存實際零起算的 tail_index、head_index 與 length。

```c
uint16_t next_index =
    (uint16_t)((board[index] & BOARD_CELL_NEXT_MASK) >> BOARD_CELL_NEXT_SHIFT);
if (next_index != BOARD_INDEX_UNSET) {
    /* next_index is already the zero-based board index. */
}
```

遍歷時先讀取目前 cell 的 NEXT 編碼，再解碼下一格。恰好遍歷 length 節後必須抵達 head_index，且 head 的 NEXT 必須為 sentinel。非 sentinel NEXT 值就是下一個 index，且必須小於 BOARD_CELLS。

### 3.2 更新規則

令 old_head=head_index、old_tail=tail_index，新頭格為 next_index。所有 collision 與格式驗證必須在任何 word 寫入前完成。

**一般移動、不成長：**

- **length==1：** old head 同時是 old tail。將原 head word 清為 BOARD_CELL_NEXT_UNSET，再將 next cell 設為 SNAKE、NEXT=sentinel，並令 head_index=tail_index=next_index。這個分支到此結束；不得建立舊 head 到新 head 的 link。
- **length>1：**
  1. 先讀取 old tail word 的 NEXT，解碼並保存 new_tail_index；它必須存在且小於 BOARD_CELLS。
  2. 清除 old tail 的 SNAKE，並將其 NEXT 設為 sentinel；若 next_index 正好是 old_tail，該格之後再設為新 head。
  3. 將 old head 的 NEXT 設為 next_index（直接 index），保留 old head 的 SNAKE flag。
  4. 將 next cell 設為 SNAKE、清除 BERRY，並將 NEXT 設為 sentinel。
  5. 更新 head_index=next_index、tail_index=new_tail_index；length 不變。

**成長：**
1. 舊 tail 不釋放，tail_index 不變。
2. 將 old head 的 NEXT 設為 next_index（直接 index）。
3. 將 berry cell 的 BERRY 清除、SNAKE 設定，NEXT 設為 sentinel。
4. 更新 head_index=next_index、length++。
5. 完成鏈與 board 更新後再產生下一顆 berry。

**滿容量：**
當 length==BOARD_CELLS 時，所有格都是蛇節，不可能有 berry。一般移動只能在 next_index==old_tail 時合法；先保存 old tail 的 NEXT，再清除舊 tail、將舊 head 指向 next_index，最後把 next_index 設為新 head。tail_index 更新為先前保存的 successor。成長不可能發生。

### 3.3 蛇身不變量

每個有效 tick 後：

1. 1 <= length <= BOARD_CELLS。
2. head_index < BOARD_CELLS 且 tail_index < BOARD_CELLS。
3. 從 tail 沿 NEXT 遍歷恰好 length 節，最後一節等於 head。
4. 每節均有 SNAKE flag，座標均在 bounds 內。
5. 相鄰蛇節的 Manhattan distance 恰為 1。
6. 所有蛇節座標互不重複。
7. head 的 NEXT 為 sentinel；每個非 head 蛇節的 NEXT 直接儲存下一個有效蛇節的零起算 index。
8. SNAKE flag 數量恰等於 length；若 berry_index=sentinel，BERRY flag 數量必須為 0；否則 berry_index < BOARD_CELLS、恰有一個 BERRY flag，且該格 index 必須等於 berry_index。
9. 非蛇格 NEXT 必須為 sentinel；任何 cell 不得同時有 SNAKE 與 BERRY。

### 3.4 Renderer 讀取介面

```c
uint16_t game_snake_copy_cells(const GameState *g, Cell *out, uint16_t capacity);
```

只在 capacity >= g->length 且參數有效時完整複製 tail→head sequence；沿 board NEXT 遍歷並將 index 轉成 Cell，不建立第二份長期蛇身資料。Renderer 以最後一節作 head，其餘作 body。蛇佔滿 board 時不會有 berry。

## 4. GameState、遊戲規則與更新交易

### 4.1 型別與核心狀態

```c
typedef enum Direction {
    DIR_UP = 0,    /* z - 1；world +Z */
    DIR_RIGHT = 1, /* x + 1 */
    DIR_DOWN = 2,  /* z + 1；world -Z */
    DIR_LEFT = 3   /* x - 1 */
} Direction;

typedef enum GameStatus {
    GAME_RUNNING,
    GAME_PAUSED,
    GAME_OVER,
    GAME_WON
} GameStatus;

struct GameState {
    uint16_t board[BOARD_CELLS];
    uint16_t head_index;
    uint16_t tail_index;
    uint16_t length;
    uint16_t berry_index; /* BOARD_INDEX_UNSET means no berry */
    Direction direction;
    Direction pending_direction;
    uint8_t has_pending_direction;
    GameStatus status;
    uint32_t tick_interval_ms;
    uint32_t rng_state;
    uint64_t render_revision;
};
```

`Cell` 必須以 `_Static_assert(sizeof(Cell)==2, ...)` 檢查目標 ABI；但它不是 GPU vertex ABI，renderer 仍需明確轉換為 `CubeInstance`。

### 4.2 初始狀態（新規格自行定義）

- 蛇長度 3，head=(17,12)、body=(17,13)、tail=(17,14)；初始化 board index：tail=(17,14) → index 507，body=(17,13) → index 472，head=(17,12) → index 437；設定 board[507] NEXT=472、board[472] NEXT=437、board[437] NEXT=BOARD_INDEX_UNSET，三格皆設 SNAKE；head_index=437、tail_index=507、length=3。
- 初始方向 DIR_UP。
- 預設速度間隔 102 ms。
- 初始化時 berry_index=BOARD_INDEX_UNSET；第一顆 berry 從 EMPTY 格等機率選取，spawn 成功後寫入實際 index。
- `GAME_RUNNING`、`has_pending_direction=0`；berry spawn 成功後 `berry_index < BOARD_CELLS`。
- 初始 `render_revision=1`。

這是新規格的起始配置，不依賴也不聲稱複製舊原始碼行為。

### 4.3 Public API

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

- `game_init`：只對未初始化的 GameState 呼叫。
- `game_reset`：只對已初始化 GameState 呼叫；從舊 revision 產生新 revision，不得重設為相同 revision。
- `game_queue_direction`：只接受有效方向；禁止目前方向的反方向；每 tick 一個 pending slot，採 first-valid-input-wins。
- `game_step`：只處理一個 simulation tick；若非 GAME_RUNNING，立即返回。
- `game_validate_invariants`：Debug/Test 全量檢查 16-bit board 與 NEXT chain；Release 不必每 tick 全盤掃描。

### 4.4 reset 與清零

GameState 不含 heap pointer、COM pointer 或作業系統 handle，因此 reset 可以清零整個結構：

```c
static void game_initialize_fields(GameState *g, uint32_t seed);
/* Helper initializes every field except render_revision. */

void game_reset(GameState *g, uint32_t seed)
{
    uint64_t next_revision = g->render_revision + 1u;
    if (next_revision == 0u)
        next_revision = 1u;

    memset(g, 0, sizeof(*g));
    game_initialize_fields(g, seed);
    g->render_revision = next_revision;
}
```

`game_init` 對未初始化物件不讀舊 revision：先清零並呼叫同一 initializer，最後固定設為 1。`game_reset` 僅能對已初始化物件呼叫。

這個清零量只有約數 KB，且只在 restart 執行。`game_initialize_fields` 必須初始化所有非 revision 欄位，且不得自行改寫 revision；`game_reset` 在該 helper 結束後最後寫入 `next_revision`。使用標準 C `memset`，不手寫 `REP STOSQ`、SSE 或 AVX2。編譯器/UCRT 會依目標與最佳化選擇實作；沒有針對實際 UCRT64 build 的組合語言與量測，就不能聲稱手寫指令較快。reset 後必須重設所有有效 metadata 與 16-bit board cells、PRNG 與狀態旗標。由於空格的 NEXT 必須是 sentinel，initializer 必須在 memset 後呼叫 game_board_clear 逐格填入 BOARD_CELL_NEXT_UNSET；不得把 memset 後的全零 board 當成合法空棋盤。

`render_revision` 必須改變，讓 Renderer 在下一次 render 重建 instance list。清零不是安全抹除或密碼學 zeroization。

### 4.5 每 tick 更新順序

每 tick 必須視為一筆不可留下半套鏈結/board 更新的交易：

1. 若不是 GAME_RUNNING，返回。
2. 取得 candidate direction：有 pending input 就使用該方向，否則沿用目前方向。確認其有效且不是反方向。
3. 由 head_index 轉成 Cell，計算 next Cell；先檢查 bounds，禁止 uint8_t wraparound，再轉成 next_index。
4. 讀取 target_word。若 SNAKE/BERRY 同時為 1、非蛇格 NEXT 不為 sentinel，或 game_cell_is_berry(target_word) 與 (berry_index == next_index) 不一致，視為目標格/berry metadata 損毀並停止；另須保證 berry_index 為 sentinel 或小於 BOARD_CELLS。不得開始 commit。
5. will_grow = game_cell_is_berry(target_word)。
6. 若 target_word 有 SNAKE flag，只允許 !will_grow 且 next_index==tail_index；其他情況 GAME_OVER，不修改 board。
7. 若 length>1，先保存 old tail word 並解碼 old_tail_successor；驗證 successor 存在且在 bounds 內。若 length==1，不解碼 successor。
8. Commit 一般移動或成長，嚴格依第 3.2 節順序更新 NEXT 與 flags。不得在碰撞驗證前改動任何 board word。
9. 更新 direction，清除已消耗的 pending input。
10. 若成長，套用速度遞增規則，並在 board 更新完成後產生下一顆 berry；若沒有 EMPTY 格，設定 GAME_WON，並令 berry_index=BOARD_INDEX_UNSET。
11. 所有視覺狀態完成後，只增加一次 render_revision。
12. Debug/Test 執行 game_validate_invariants。

對於 bounds/collision/格式驗證失敗，board、head_index、tail_index 與 length 不得修改。GAME_OVER 狀態是遊戲狀態變更；若日後加入畫面文字/overlay，須明確定義對應 render invalidation。

### 4.6 速度規則

- 初始 `tick_interval_ms=102`。
- 每次成功吃到 berry，若新 length 小於或等於 40 且 interval 大於 28 ms，減少 2 ms。
- 最低 28 ms；達下限後維持。
- 若改變規則，更新 game tests 和本文，不可讓 host 使用另一組速度常數。

### 4.7 Berry selection

只將 SNAKE=0 且 BERRY=0 的格視為 EMPTY；這些格的 NEXT 必須為 sentinel。採兩次 board scan：

1. 計算 EMPTY cell 數 `empty_count`。
2. 若為 0，令 `berry_index=BOARD_INDEX_UNSET` 並回傳 false。
3. 用 unbiased bounded RNG 產生 `k ∈ [0, empty_count)`。
4. 再掃描 board，選取第 k 個 EMPTY cell，設定該格 BERRY flag，並將其零起算 index 寫入 `berry_index`。

不可用「隨機起點後選第一格空格」當作等機率抽樣；空格的位置分布會影響結果。

### 4.8 PRNG

使用 GameState 私有 xorshift32，不使用全域 `srand/rand`：

```c
x ^= x << 13;
x ^= x >> 17;
x ^= x << 5;
```

狀態必須非零；seed 為 0 時替換固定常數 `0x6D2B79F5`。所有運算使用 `uint32_t`，依賴 unsigned wraparound，不得改成 signed overflow。

xorshift32 的非零狀態域大小為 `UINT32_MAX`，bounded sampling 不能假裝有 2^32 個狀態。令 `r = next() - 1u`、`domain = UINT32_MAX`、`limit = domain - (domain % bound)`；若 `r >= limit` 就重抽，否則回傳 `r % bound`。前置條件 `bound>0`。互動 seed 可由 host 的 QPC 與 `GetTickCount64` 組合；測試使用明確固定 seed。這不是密碼學 RNG。

---

## 5. Win32 host 與時間控制

### 5.1 Ownership

`App` 只存在於 `main_win32.c`，擁有 HWND、GameState、Renderer、QPC timing 與 pending flags。WndProc 透過 `WM_NCCREATE` 將 App pointer 放入 `GWLP_USERDATA`，後續用 `GetWindowLongPtrW` 取回。不使用全域 GameState/Renderer pointer。

### 5.2 固定 tick

使用 `QueryPerformanceCounter` / `QueryPerformanceFrequency`，不以 WM_TIMER 當精確時鐘。

- 啟動時檢查 QPC frequency > 0。
- 以整數運算換算 tick interval，採 quotient/remainder 避免直接計算 `frequency * milliseconds` 的不必要中間乘積。
- 使用 accumulator；每個完整 interval 執行一次 `game_step`。
- 每次 step 後重新讀取 `tick_interval_ms`，令吃 berry 後的加速從下一個 tick 起生效。
- 每輪最多 catch-up 4 ticks。超過上限後丟棄過期 backlog（accumulator clamp 至下一個 tick 前），避免拖曳視窗或 debugger 暫停後無限追趕。這代表嚴重停頓時遊戲時間會變慢，是刻意的穩定性策略。
- PAUSED、GAME_OVER、GAME_WON 不累積 tick。
- pause/resume/restart/minimize/restore 時重設 previous QPC 和 accumulator，避免將非遊戲時間轉成大量 catch-up ticks。
- 用 `MsgWaitForMultipleObjectsEx` 或等效 message-aware wait，不 busy-wait。
- 只有在 `redraw_pending` 且視窗可見時 render。成功 render 後才清掉 pending。

### 5.3 Window messages

| Message | 行為 |
|---|---|
| WM_NCCREATE | 綁定 App pointer |
| WM_SIZE | 只記錄尺寸/resize flag；不在 callback 內呼叫 ResizeBuffers |
| WM_KEYDOWN | 方向鍵 queue input；Space pause/resume；R restart |
| WM_PAINT | BeginPaint/EndPaint 並設定 redraw pending |
| WM_ERASEBKGND | 由 D3D 完成背景，不做 GDI 填色 |
| WM_CLOSE | 設定 close flag，由 main loop 統一 shutdown |
| WM_DESTROY | PostQuitMessage |
| WM_NCDESTROY | 清除 GWLP_USERDATA |

Space 必須排除 auto-repeat（檢查 keydown lParam bit 30）。WndProc 不得呼叫 `game_step`、Map、Draw、Present 或 ResizeBuffers。視窗最小化時暫停模擬與 rendering；restore 後重設時鐘並排程 redraw。

### 5.4 Shutdown

`App` 與 `Renderer` 以 `{0}` 初始化。`renderer_shutdown` 可對全零或部分初始化的 Renderer 安全呼叫，並可重複呼叫。先解除 context state，再釋放 owned COM pointers、設為 NULL。`app_shutdown` 先 shutdown Renderer，再 DestroyWindow、UnregisterClass，最後清空 host 狀態。所有初始化失敗路徑都必須流向同一清理入口。

### 5.5 Host ABI 與 App lifecycle

```c
typedef struct App {
    HINSTANCE instance;
    HWND hwnd;
    ATOM window_class_atom;
    GameState game;
    Renderer renderer;
    LARGE_INTEGER qpc_frequency;
    LARGE_INTEGER qpc_previous;
    uint64_t accumulator_qpc;
    UINT pending_width;
    UINT pending_height;
    int exit_code;
    bool close_requested;
    bool minimized;
    bool resize_pending;
    bool redraw_pending;
} App;
```

`wWinMain` 先建立 `App app = {0};`，依序呼叫 `app_init`、`app_run`、`app_shutdown`。`app_init` 負責註冊 window class、建立 HWND、取得 client rect、初始化 QPC、game 與 renderer；每一步失敗都保留原始 Win32 error/HRESULT 並跳到統一 shutdown。`app_run` 是唯一執行 game ticks、resize 與 renderer 的主迴圈。WndProc 只更新輸入/flags。`WM_NCCREATE` 的 `CREATESTRUCTW::lpCreateParams` 傳入 App pointer，存入 `GWLP_USERDATA`。

---

## 6. D3D11.1 runtime、Feature Level 與 device 建立

### 6.1 三個概念不可混淆

- **D3D11.1 runtime/API**：作業系統提供的 D3D11 runtime 版本。
- **COM interface version**：例如 `ID3D11Device` / `ID3D11Device1`、`ID3D11DeviceContext` / `ID3D11DeviceContext1`。較新 interface 透過 QueryInterface 取得，並非只因 header include 就存在。
- **Feature Level**：裝置所支援的硬體功能級別，例如 `D3D_FEATURE_LEVEL_11_1` 或 `_11_0`。

三者互相關聯但不相等。這個專案目標是 D3D11.1+：啟動時須確認可取得 `ID3D11Device1` 與 `ID3D11DeviceContext1`；預設另要求實際 Feature Level 11_1。Feature Level 11_0 compatibility mode 只放寬 feature level，不放寬 D3D11.1 runtime/interface 要求。

### 6.2 建立 Device

使用 `D3D11CreateDevice`：

- `pAdapter=NULL`、`DriverType=D3D_DRIVER_TYPE_HARDWARE`。
- Feature level array 明確列出 `{D3D_FEATURE_LEVEL_11_1, D3D_FEATURE_LEVEL_11_0}`；不要傳 NULL，因為 NULL 的預設陣列不會要求 11_1。
- 記錄原始 HRESULT 與實際回傳 feature level。
- Strict mode：只接受回傳 11_1。
- 明確 compatibility mode：接受回傳 11_0。
- 不把 `E_INVALIDARG` 解讀成一般 GPU 不支援 11_1。當 runtime 不支援 11.1、但 array 包含 11_1 時，API 會直接回傳 E_INVALIDARG；本專案 Win10/11 target 應將它視為 runtime/參數路徑失敗，記錄並停止，不得無條件偷偷 retry 11_0。
- 若傳入非 NULL adapter，DriverType 必須配合 `D3D_DRIVER_TYPE_UNKNOWN`；本 baseline 不指定 adapter，所以不採此分支。
- 不自動 fallback 到 WARP。WARP 只可用於明確標記的軟體診斷，不可當作 HD 4400 硬體測試。

成功後對 `ID3D11Device` 與 immediate `ID3D11DeviceContext` 分別 QueryInterface 取得 `ID3D11Device1`、`ID3D11DeviceContext1`。以 `ID3D11Device_QueryInterface(base_device, &IID_ID3D11Device1, (void **)&renderer->device)` 與 `ID3D11DeviceContext_QueryInterface(base_context, &IID_ID3D11DeviceContext1, (void **)&renderer->context)` 執行；本規格的 Renderer 只保存 1. interface pointer：將 D3D11CreateDevice 回傳的 base pointers 當作暫存，完成兩次 QI 後 Release 暫存 base references。之後所有 inherited/base methods 也以 pointer 實際型別呼叫 `ID3D11Device1_*`、`ID3D11DeviceContext1_*` 的 COBJMACROS，例如 `ID3D11Device1_CheckFeatureSupport`、`ID3D11Device1_CreateBuffer`、`ID3D11DeviceContext1_Map`、`ID3D11DeviceContext1_ClearState`；不要把 `ID3D11DeviceContext1 *` 傳給第一參數型別為 `ID3D11DeviceContext *` 的 macro。Renderer shutdown 時分別 Release 存下的 Device1/Context1 references。這使編譯期 interface 型別與持有的 COM reference 一致。

### 6.3 Optional capabilities

本 baseline 不使用 D3D11.1 optional methods，因此不需要為了「確認 11.1」而查詢 `D3D11_FEATURE_D3D11_OPTIONS`。若未來加入 dynamic constant buffer/SRV `WRITE_NO_OVERWRITE`、constant-buffer suballocation 等 feature，必須先以 `ID3D11Device::CheckFeatureSupport` 查詢對應 capability，再實作有明確 fallback 的路徑。不能把 COM interface QI 成功當成所有 optional capability 都存在。

Debug Layer 僅在 Debug build 啟用。若系統未安裝對應 Graphics Tools/Debug Layer，必須明確回報建立 Device 失敗；不允許靜默去掉 Debug flag 後把該次執行標記成 Debug Layer 測試。

---

## 7. DXGI swap chain、resize 與 presentation

### 7.1 建立與 Factory ownership

由已建立的 D3D device 取得與它關聯的 DXGI factory：

1. `ID3D11Device1_QueryInterface(device, &IID_IDXGIDevice, (void **)&dxgi_device)`
2. `IDXGIDevice_GetAdapter(...)`
3. `IDXGIAdapter_GetParent(... IID_IDXGIFactory2 ...)`
4. `IDXGIFactory2_CreateSwapChainForHwnd(...)`

這些暫存 COM pointers 在成功/失敗路徑都要 Release。使用與 device 關聯的 factory，避免未驗證的全域 factory/adapter mismatch。

### 7.2 Swap-chain baseline

Windows 10/11 使用 `IDXGIFactory2::CreateSwapChainForHwnd`：

| 欄位 | 設定 |
|---|---|
| Width/Height | 非零 client size |
| Format | DXGI_FORMAT_R8G8B8A8_UNORM |
| BufferCount | 2 |
| BufferUsage | DXGI_USAGE_RENDER_TARGET_OUTPUT |
| SampleDesc | Count=1、Quality=0 |
| Scaling | DXGI_SCALING_STRETCH |
| SwapEffect | DXGI_SWAP_EFFECT_FLIP_DISCARD |
| AlphaMode | DXGI_ALPHA_MODE_UNSPECIFIED |
| Flags | 0 |

同一 HWND 不建立多個 flip-model swap chains；不混用 GDI 直接繪製同一個 HWND。每 frame 正常使用 `Present(1,0)`，以一個 vertical blank interval 作同步要求。

Flip model 讓 DWM 可直接從共享的 swap-chain back buffers 做 composition，通常比 bitblt model 少一次 back-buffer 到 redirection surface 的複製。但這不代表應用程式、runtime、driver、DWM 到 scanout 的整條路徑必然 zero-copy；不得將 flip model 宣稱成 GPU 端完全沒有複製。

### 7.3 Present semantics

- `Present(1,0)` 的 SyncInterval=1 要求至少同步一個 vertical blank；它可能造成 CPU 等待/節流，使用者觀察到的 frame interval 不等於 shader execution time。
- Flip-model back buffer 不可假設跨 Present 保留完整畫面；每次 render 都 Clear 並重畫 board 與 cubes。
- 在下一個 render frame 重新綁定 back-buffer RTV。
- `Present` 回傳 HRESULT；處理 `DXGI_ERROR_DEVICE_REMOVED`、`DXGI_ERROR_DEVICE_RESET`，記錄原始 HRESULT 並查 `GetDeviceRemovedReason`。
- `DXGI_STATUS_OCCLUDED` 是可辨識的 occlusion 狀態；可暫停 render，等視窗重新可見後 redraw。
- 不使用 dirty rect partial presentation 作 baseline；本遊戲每次重畫完整 board，而且採 FLIP_DISCARD。

### 7.4 ResizeBuffers 的完整 reference rule

WndProc 只記錄 resize。主 loop 處理 resize 時：

1. 若 width 或 height 為 0，視為 minimized，不呼叫 ResizeBuffers。
2. `ID3D11DeviceContext1_ClearState(context)`，解除 context 中所有 resource/view bindings。
3. Release 所有 back-buffer resource references、RTV，以及任何其他直接/間接持有 back buffer 的 view/command-list references。
4. 呼叫 `IDXGISwapChain1_ResizeBuffers`。
5. `GetBuffer(0)` 取得新 back buffer，建立新的 RTV。
6. 重建 size-dependent depth texture/DSV。
7. 更新 aspect-preserving viewport/projection。
8. 之後 render frame 完整重綁 pipeline state。

Microsoft 的 ResizeBuffers 契約要求所有 direct 與 indirect back-buffer references 都釋放；只 Release 自己保存的 RTV 不足以保證成功。這裡用 ClearState 是因為 baseline 每 frame 都重新設定必要 pipeline state；若將來要保留部分 state，必須逐項證明不再引用 back buffer。

Resize 不重建 cube mesh、board mesh、shader、instance VB 或 scene CB，除非該資源本身依 viewport size 建立。失敗時保留 HRESULT、保留 resize pending/error state，不得假裝尺寸已更新。

---

## 8. GPU resources、D3D11 objects 與資料流

### 8.1 Resource 與用途

| Resource | D3D11 描述 | 本案用途／pipeline 位置 |
|---|---|---|
| Cube VB | IMMUTABLE + VERTEX_BUFFER | 24 × 24 = 576 bytes；IA vertex fetch |
| Cube IB | IMMUTABLE + INDEX_BUFFER | 36 × uint16_t = 72 bytes；IA index fetch |
| Board VB | IMMUTABLE + VERTEX_BUFFER | 4 × 20 = 80 bytes；IA vertex fetch |
| Instance VB | DYNAMIC + CPU_ACCESS_WRITE + VERTEX_BUFFER | 最多 945 筆 per-instance center/kind；IA 第二個 input slot |
| Scene CB | DEFAULT + CONSTANT_BUFFER | VS/PS 共用的 view-projection、lighting 與顏色常數 |
| Back buffer + RTV | swap-chain buffer + RENDER_TARGET view | OM render target，最終畫面輸出 |
| Depth texture + DSV | DEFAULT + DEPTH_STENCIL view | OM depth/stencil attachment |
| VS/PS objects | compiled shader bytecode 建立的 shader objects | VS vertex processing、PS pixel shading |
| InputLayout | shader input signature + element descriptors | 描述 IA stream 欄位如何組成 VS input |

Immutable buffers 建立時提供初始資料；instance VB 的 ByteWidth=945*16=15,120 bytes。Scene CB 為 144 bytes，符合 16-byte 對齊。MiscFlags=0；一般 vertex/index buffer 的 StructureByteStride=0。資源描述只決定 D3D resource contract，不等於指定實體 VRAM/系統記憶體位置；實際 placement 由 runtime/driver/OS 管理。

### 8.2 CPU/GPU ABI

```c
typedef struct CubeVertex {
    float position[3];
    float normal[3];
} CubeVertex; /* 24 bytes */

typedef struct BoardVertex {
    float position[3];
    float uv[2];
} BoardVertex; /* 20 bytes */

typedef struct CubeInstance {
    float center[3];
    uint32_t kind;
} CubeInstance; /* 16 bytes */
```

以 _Static_assert 驗證 sizeof 與 offsetof(kind)==12。InputLayout 將 CubeVertex stream slot 0 定義為 per-vertex POSITION0/NORMAL0；slot 1 定義為 per-instance INSTANCECENTER0/INSTANCEKIND0，step rate=1。INSTANCEKIND0 使用 DXGI_FORMAT_R32_UINT，VS input 應使用對應 uint 型別。

InputLayout 不是 vertex buffer，也不會自行搬運頂點；它是 IA 解讀 buffer bytes 的格式描述，且建立時必須與 VS bytecode input signature 相容。ReactOS/Wine 的 d3d11_device_CreateInputLayout 將 element descriptors 與 shader bytecode 傳入 d3d_input_layout_create，再把其內部 declaration 綁到 WineD3D context；這是「格式描述 → 下層 vertex declaration」的直接例子，不代表 Windows UMD 內部採用相同結構。

### 8.3 D3D11 object / function 對照

以下「ReactOS 對照」是 ReactOS tree 內 Wine D3D11 相容層的實際 wrapper/委派關係；「推論」是對 D3D11 物件責任與 pipeline 的解釋，不是 Microsoft 私有實作的斷言。

| API／物件 | ReactOS/Wine 可觀察的工作 | 在本案的實際角色 |
|---|---|---|
| ID3D11Device::CreateBuffer | d3d11_device_CreateBuffer 呼叫 d3d_buffer_create，成功後回傳 buffer interface | 建立有特定 Usage/Bind/CPU access contract 的 GPU resource；不會因此把資料直接畫出來 |
| ID3D11Device::CreateInputLayout | d3d_input_layout_create 解析 element 描述與 VS bytecode | 固定 IA 如何從多個 stream 取出 attribute |
| CreateVertexShader／CreatePixelShader | wrapper 建立對應 shader object，保存/交由 WineD3D shader abstraction 處理 bytecode | 建立可被 context 綁定的 shader state；建立 shader 不等於執行 shader |
| IASetInputLayout | 轉成 WineD3D vertex declaration | 設定 vertex fetch 的欄位解碼方式 |
| IASetVertexBuffers | 將 buffer、offset、stride 轉成 stream source state | 指定 vertex 與 instance 資料來源；slot/step rate 決定每頂點或每 instance 前進 |
| IASetIndexBuffer | 將 buffer、DXGI format、offset 轉成 index-buffer state | 指定 index fetch；R16_UINT 對應本案 16-bit index |
| IASetPrimitiveTopology | 將 D3D topology 轉為 WineD3D primitive type | 指定 index/vertex 如何組成 triangle strip/list 等 primitive |
| VSSetShader／PSSetShader | 將 D3D shader object 對應到 stage shader | 設定 VS/PS 程式；shader stage 本身在 Draw 時才參與工作 |
| VSSetConstantBuffers／PSSetConstantBuffers | 共用 helper 將 buffer/offset/count 轉成 shader constant-buffer state | 將 SceneConstants 綁到 shader slot；不等於每次 Set 都立即執行 GPU 工作 |
| OMSetRenderTargets | 將 RTV/DSV view 轉為 WineD3D render-target/depth view state | 指定 pixel output 寫入的 render target 與 depth attachment |
| RSSetViewports／RSSetState | 將 viewport/rasterizer 描述轉為下層 state | 控制 viewport transform、裁切/光柵化相關設定 |
| OMSetBlendState／OMSetDepthStencilState | 更新 output-merger state | 控制 blend、depth/stencil 測試與寫入 |
| ClearRenderTargetView／ClearDepthStencilView | 對指定 view 發出 clear 操作 | 清除 render target/depth attachment；不是以 PS 畫滿矩形 |
| Map／Unmap | 轉換 map type，委派到 WineD3D resource/context map/unmap | 暫時取得 CPU 可存取的 resource 位址並結束 mapping；不等於一般 heap pointer |
| Draw／DrawIndexedInstanced | 轉成 WineD3D context draw call | 提交一個 graphics draw workload；讓目前已設定的 IA、shader、rasterizer、OM state 一起生效 |
| Present | 走 swap-chain presentation path | 將完成的 back buffer 交給 DXGI/display presentation 流程 |

這些 API 大多是「更新 context state」或「描述資源」；不能簡化成每呼叫一次就必定產生一個獨立 GPU command packet。真正 draw 工作以 Draw 類呼叫為邏輯提交點，但 runtime/UMD 可延遲、合併或重新編排底層工作。

### 8.4 Map、WRITE_DISCARD 與 buffer 更新

只有 render_revision 改變或 upload_valid==false 才重建並上傳 instance list：

1. CPU 沿 board NEXT chain 產生完整 tail→head instance list，再附加 berry。
2. 驗證 instance_count <= BOARD_CELLS。
3. 對 instance VB 呼叫 Map(..., D3D11_MAP_WRITE_DISCARD, ...)。
4. Map 成功後只做順序 memcpy；不讀 mapped memory、不在 mapped window 內呼叫其他 immediate-context API。
5. 呼叫 Unmap；成功完成後才更新 uploaded revision。

Map 回傳的 pData、RowPitch、DepthPitch 是 mapped subresource 的暫時 CPU view；buffer 的 RowPitch/DepthPitch 不用來推導 instance stride，instance stride 仍由 IASetVertexBuffers 的 stride 指定。ReactOS/Wine 的 Map wrapper 會先將 pData 設 NULL，將 D3D11 map type 轉為 WineD3D map flags，成功後才填入 data/pitch；Unmap 再委派下層 context。此程式路徑支持 Map 是受控 resource mapping 的觀察，但不能推論 Windows runtime 一定如何分配記憶體。

WRITE_DISCARD 令整個 mapped subresource 的舊內容視為 undefined。本案每次覆寫完整有效 instance list，故不依賴舊內容。Driver 可能透過 backing-store renaming 等策略降低 GPU/CPU hazard，但 API 不保證 renaming、zero-copy、固定記憶體類型或 Map 永不阻塞。若 Map 失敗不得 Unmap，也不得把舊 instance list 當成新 GameState 的畫面。

不使用 WRITE_NO_OVERWRITE append ring：本 workload 是一次完整替換的單一 batch，沒有多段 append producer。Map 的效能與 stall 必須在實際 Windows driver 上量測。

### 8.5 Pipeline state 與 Renderer ownership

固定 baseline：opaque blend；depth test enabled、DepthWriteMask=ALL、DepthFunc=LESS、stencil disabled；SOLID rasterizer、BACK-face culling、FrontCounterClockwise=FALSE、DepthClipEnable=TRUE；viewport MinDepth/MaxDepth=0/1。Cube index winding 與 board strip winding 必須符合 front-face convention。OMSetRenderTargets 綁單一 RTV/DSV；不使用 MSAA。

```c
typedef struct Renderer {
    ID3D11Device1 *device;
    ID3D11DeviceContext1 *context;
    IDXGISwapChain1 *swap_chain;
    ID3D11RenderTargetView *rtv;
    ID3D11Texture2D *depth_texture;
    ID3D11DepthStencilView *dsv;
    ID3D11Buffer *cube_vb, *cube_ib, *board_vb;
    ID3D11Buffer *instance_vb, *scene_cb;
    ID3D11VertexShader *board_vs, *cube_vs;
    ID3D11PixelShader *board_ps, *cube_ps;
    ID3D11InputLayout *board_layout, *cube_layout;
    ID3D11RasterizerState *rasterizer_state;
    ID3D11DepthStencilState *depth_state;
    CubeInstance cpu_instances[BOARD_CELLS];
    UINT instance_count, width, height;
    D3D11_VIEWPORT viewport;
    D3D_FEATURE_LEVEL feature_level;
    uint64_t uploaded_render_revision;
    bool upload_valid;
} Renderer;
```

Renderer 擁有所有列出的 COM references；App 不直接操作它們。若實際程式使用 default blend state 而不建立 BlendState object，刪除對應欄位即可，不能保留未使用的 owned pointer。函式契約：

```c
HRESULT renderer_init(Renderer *, HWND, UINT, UINT, bool require_fl11_1);
HRESULT renderer_resize(Renderer *, UINT, UINT);
HRESULT renderer_render(Renderer *, const GameState *);
void renderer_shutdown(Renderer *);
```

renderer_init 僅對全零物件呼叫，建立 device/interface、swap chain、size resources、geometry、shaders 與 state objects；任何失敗都可走安全 shutdown。renderer_resize 只重建 back-buffer/depth/viewport 資源。renderer_render 只由 immediate-context owner thread 呼叫。renderer_shutdown 先 ClearState，再 Release 所有非 NULL owned COM interfaces 並設 NULL，可重複呼叫。

---

## 9. Geometry、constant buffer、shader 與畫面生成

### 9.1 Geometry 與 instance 語意

- Cube：24 個 vertices、36 個 uint16 indices；每面獨立 normal，避免跨面平滑。
- Board：4-vertex triangle strip；pixel shader 依 UV 產生 checker/grid，不為每格建立 geometry。
- 每個蛇節與 berry 共用同一 cube VB/IB；instance data 提供 center 與 kind。
- 不建立 per-cube resource、per-cube shader 或 per-cube draw call。

座標：
- world_x = cell.x - 17.0f
- world_z = 13.0f - cell.z
- cube center world_y = 0.25f
- board plane y=0，bounds x=[-17.5,17.5]、z=[-13.5,13.5]。
- cube 尺寸 0.86 × 0.50 × 0.86；底面貼近 board，cell 間約 0.14 unit 空隙。
- DIR_UP 對應 z-1/world +Z；DIR_RIGHT 對應 x+1/world +X。

### 9.2 Scene constant buffer

```c
typedef struct SceneConstants {
    float view_proj[16]; /* 64 bytes */
    float light_dir[4];  /* 16 */
    float ambient[4];   /* 16 */
    float diffuse[4];   /* 16 */
    float body_color[4];/* 16 */
    float berry_color[4];/* 16 */
} SceneConstants;       /* 144 bytes */
```

以 _Static_assert 驗證 size=144 與每欄位 offset。HLSL cbuffer b0 順序相同，matrix 使用 row_major。CPU row-vector：clip = position * view * projection；HLSL 用 mul(float4(position,1), view_proj)。144 bytes 是 16-byte multiple，使用 DEFAULT constant buffer；camera/light 改變才以 UpdateSubresource 更新。Head 顏色由 kind 選擇，不增加 CB 欄位。

### 9.3 Camera 與 viewport

Top-down left-handed orthographic camera：eye=(0,24,0)、target=(0,0,0)、up=(0,0,1)，near/far=0.1/50，projection 範圍 width=38.5、height=29.7。Viewport 保持 35:27；視窗多出的區域 letterbox，避免格子變形。Resize 時重新計算 viewport 與 size-dependent resources。D3D clip-space depth 為 [0,1]。math helper 對零向量、eye==target、up 平行 forward、NaN/Inf、非法 near/far 回傳 false。

### 9.4 Shader stages

| Shader | Input / output 職責 | 本案計算 |
|---|---|---|
| Board VS | 將 board position 轉 clip-space，傳遞 UV | 只轉換四角 |
| Board PS | 產生 board pixel color | checker/grid |
| Cube VS | IA 組成的 vertex + instance data → clip position、normal、kind | instance center 平移、view-projection |
| Cube PS | 依插值 normal/kind 算 pixel color | head/body/berry 顏色與 ambient+diffuse |

Entry points：board_vs_main/cube_vs_main（vs_5_0），board_ps_main/cube_ps_main（ps_5_0）。Board PS 做 checker/grid；Cube PS 依 kind 選 head 灰、body 白、berry 紅，再做固定 ambient+diffuse lighting。全部 opaque、alpha=1。第一版不建立 texture/SRV/sampler/shadow map。

Runtime shader compile 使用 D3DCompileFromFile；shader path 以 executable directory 為基準，不依賴 current working directory。Compiler failure 必須輸出完整 error blob。

HLSL 編譯輸出 bytecode；CreateVertexShader/CreatePixelShader 建立可綁定的 shader object；CreateInputLayout 依 VS input signature 驗證 IA layout。三者分別是「程式編譯」、「shader object 建立」、「輸入資料格式契約」，不可混為一個 GPU pipeline stage。shader object 建立時不執行 VS/PS；shader 只在相應 draw 的 pipeline work 中被執行。

### 9.5 Draw sequence

每次有效 render：

1. revision 改變時先 staging、Map/WRITE_DISCARD/copy/Unmap。
2. 綁定 RTV/DSV 與 viewport；ClearRenderTargetView、ClearDepthStencilView。
3. Board pass：board InputLayout/VB、TRIANGLESTRIP、board VS/PS、Scene CB 與固定 state；Draw(4,0)。
4. Cube pass：cube InputLayout、slot 0 Cube VB、slot 1 Instance VB、R16 index buffer、TRIANGLELIST、cube VS/PS、Scene CB 與 raster/depth/blend state。
5. DrawIndexedInstanced(36, instance_count, 0, 0, 0)。
6. Present(1,0)。

Draw/DrawIndexedInstanced、Clear、IA/VS/PS/RS/OM Set methods 回傳 void，不檢查 HRESULT；Map、Create*、ResizeBuffers、Present 等 HRESULT API 必須檢查。Revision gate 只跳過 instance rebuild/upload；flip-discard back buffer 仍須完整重畫。Expose、restore、resize 即使 GameState revision 未變也要 render。

---

## 10. D3D11 calls、runtime/driver 與 GPU pipeline 的推論

### 10.1 從應用程式到硬體的層次

```
GameState (CPU)
  └─ NEXT-chain traversal → CubeInstance staging (CPU)
       └─ Map / memcpy / Unmap
            └─ D3D11 immediate context state + Draw calls
                 └─ D3D11 runtime / vendor UMD
                      └─ WDDM kernel scheduling / memory residency
                           └─ GPU command processing
                                ├─ IA: vertex/index/instance fetch
                                ├─ VS: vertex transformation
                                ├─ clipping / primitive setup
                                ├─ rasterization
                                ├─ PS: pixel shading
                                └─ depth / blend / render-target write
                                     └─ DXGI Present → DWM/display
```

這是概念責任圖，不是所有 GPU 的固定物理拓樸。應用程式呼叫 D3D11 API，不直接寫 GPU registers 或 Intel command packets。Runtime/UMD 會維護/驗證 resource 與 context state，並將 draw/state 轉為廠商可執行的工作；WDDM 負責 OS 層 scheduling、residency、提交與同步。驅動可延遲、批次化或重排底層工作，因此「一次 Set API = 一個硬體命令」不是可用的推論。

### 10.2 D3D11 functions 與 pipeline stage

| 函式／結構 | 所在層級 | 對 pipeline 的作用／理由 |
|---|---|---|
| ID3D11Device | resource/object factory | 建立 buffer、shader、input layout、view、state object；本身不是 pipeline stage |
| ID3D11DeviceContext | command/state interface | 保存 graphics pipeline state 並接收 draw/clear/map 等操作 |
| ID3D11Buffer + D3D11_BUFFER_DESC | resource description | 描述 buffer 大小、usage、bind 與 CPU access；BindFlags 表明可能用在哪個 stage |
| D3D11_SUBRESOURCE_DATA | initial data input | CreateBuffer 時提供初始 bytes；不是長期 GPU resource |
| ID3D11InputLayout + D3D11_INPUT_ELEMENT_DESC | IA | 將 byte offsets/formats/slots/classification 對應 VS input signature |
| IASetVertexBuffers | IA | 綁 vertex/instance streams；stride/offset 與 step rate 影響 fetch |
| IASetIndexBuffer | IA | 綁 index stream；index format 決定索引寬度 |
| IASetPrimitiveTopology | IA | 決定頂點/index 組成 primitive 的方式 |
| ID3D11VertexShader | VS | 對每個被處理 vertex 執行 vertex shader；instancing 令 instance data 在同一 draw 中變化 |
| ID3D11PixelShader | PS | 對 rasterizer 產生的 pixel/fragment work 執行 pixel shader |
| VSSetConstantBuffers／PSSetConstantBuffers | VS/PS resource binding | 提供 shader constants；只綁定，不會自行啟動 shader |
| D3D11_VIEWPORT／RSSetViewports | RS | 將 clip/NDC coordinates 映射至 render-target viewport |
| ID3D11RasterizerState／RSSetState | RS | 控制 culling、fill mode、depth clipping 等 |
| ID3D11RenderTargetView | OM output | 指向可寫 render target subresource |
| ID3D11DepthStencilView | OM output | 指向 depth/stencil attachment |
| OMSetRenderTargets | OM | 綁定 render targets 與 depth/stencil view |
| ID3D11DepthStencilState | OM | 控制 depth/stencil test 與寫入 |
| ID3D11BlendState | OM | 控制 shader output 如何與 render-target 已有值合成 |
| DrawIndexedInstanced | draw submission | 以 index stream + vertex streams 產生多個 instances 的 graphics workload |
| Map/Unmap | resource CPU access | 對 resource subresource 建立/結束 CPU mapping；不是 shader stage |
| Present | DXGI/display | 將 swap-chain buffer 送入 presentation 流程；不屬於 3D shader pipeline |

### 10.3 ReactOS/Wine 的可驗證內部映射

ReactOS 的 dll/directx/wine/d3d11/device.c 提供可逐函式查核的 wrapper：

- d3d11_device_CreateBuffer 呼叫 d3d_buffer_create，表明 D3D buffer interface 是由相容層的 buffer object 建立。
- d3d11_device_context_IASetVertexBuffers 將 D3D buffer、offset、stride 填入 wined3d_stream_state，再呼叫 wined3d_device_context_set_stream_sources。這支持「IASetVertexBuffers 更新 stream-source state」的解讀。
- IASetIndexBuffer 把 buffer/format/offset 交給 wined3d_device_context_set_index_buffer；IASetPrimitiveTopology 將 topology 轉成 primitive type。
- VSSetShader／PSSetShader 將 D3D shader object 對應到 WINED3D_SHADER_TYPE_VERTEX/PIXEL 並更新 context shader state。
- set_constant_buffers 將 buffer/offset/size 轉成 wined3d_constant_buffer_state，分別以 shader type 設定。
- OMSetRenderTargets 將 RTV/DSV view 轉成 WineD3D view，再更新 render-target/depth state。
- RSSetViewports 將 D3D viewport 欄位逐項轉成 WineD3D viewport。
- DrawIndexedInstanced 最終委派 wined3d_device_context_draw_indexed，傳入 base vertex、start index、index count、start instance 與 instance count。
- ClearState 委派 wined3d_device_context_reset_state；這表示 reset context state，而不是清空 GPU framebuffer。
- Map 透過 wined3d_map_flags_from_d3d11_map_type 將 map enum 轉換，再呼叫 context/resource mapping；Unmap 對應結束 mapping。
- CreateInputLayout 將 element descriptors 與 VS bytecode 傳給 d3d_input_layout_create。

這些 wrapper 直接證實相容層的轉換與委派，不足以證明 Microsoft D3D11 runtime 的 private object layout 或 Windows UMD 的命令編碼。

### 10.4 Haswell HD Graphics 4400 對應

Intel Haswell PRM 將該代 3D pipeline 描述為 VF（vertex fetch/input assembly）、VS、CLIP、SF（setup/rasterization 前段）與 WM（pixel/fragment dispatch）等硬體功能單元。可將本案大致對應為：

1. IA vertex/index/instance streams → VF/input assembly。
2. Cube/Board VS → VS execution。
3. clip-space primitive → CLIP。
4. primitive setup、viewport/cull 與 coverage generation → SF/rasterization-related work。
5. Board/Cube PS → pixel shader threads，由 WM 相關機制派送。
6. depth/stencil、blend 與 render-target write → 後續 pixel backend/output path。

這是依 Haswell PRM 的硬體功能名稱作的近似對應；不同硬體版本可能將功能拆分、合併或以不同名稱實現。D3D11 stage 是 API programming model，不保證與晶片內部單元一對一。

### 10.5 推論可信度與尚未證實事項

| 推論 | 信心 | 理由／界線 |
|---|---|---|
| IASet* 更新 IA input state | 高 | ReactOS wrapper 明確更新 stream/index/declaration/topology state；亦符合 D3D API 契約 |
| DrawIndexedInstanced 使用 index + vertex/instance streams | 高 | wrapper 將 index/instance 參數傳入下層 indexed draw；API 定義明確 |
| VS 在 rasterization 前處理 vertex，PS 處理 rasterized pixel work | 高 | D3D pipeline programming model 與 Haswell PRM stage 描述一致 |
| WRITE_DISCARD 可能使用 resource renaming 降低 hazard | 中 | 合理的 driver 實作策略，但非 API 保證；ReactOS wrapper 不能證明 Windows UMD 的策略 |
| 每個 D3D call 對應單一硬體 packet | 不採用 | runtime/UMD 可批次化、延遲或重排，沒有公開證據支持一對一映射 |
| Windows Intel UMD 使用與 WineD3D 相同的 object/struct/command path | 不採用 | WineD3D 是另一套相容層實作，不能外推私有 Windows driver |

**非官方反編譯資料限制：**目前工作上下文與此 repository 可查核內容中，沒有提供可識別的反編譯專案、binary、版本、符號、函式位址或反編譯 listing。因此本次不能誠實宣稱已比對「非官方反編譯結果」，也不會虛構反編譯函式名稱或把推測包裝成反編譯證據。本文先以可重現的 ReactOS/Wine source、Microsoft API contract 與 Intel PRM 建立合理模型；若後續提供特定反編譯來源，可再逐函式交叉驗證。

### 10.6 來源邊界

ReactOS/Wine source 是 D3D11 API compatibility implementation；Mesa i965/Crocus 是 Linux graphics driver；Intel PRM 是特定 GPU generation 的硬體架構文件。三者可用於理解 API wrapper、公開 driver 工作分層與硬體 stage 概念，不能單獨證明 Windows 原生 runtime/Intel UMD 的私有結構、memory placement、command packet、同步或效能行為。任何性能結論仍須在目標 Windows/HD 4400 driver 上實測。

## 11. Workload-driven optimization 與量測

### 11.1 已知工作量

- 16-bit board：945 × 2 = 1,890 bytes（flags 與 NEXT 共存於每格）。
- （不另配置蛇身 ring）。
- 最大 instance upload：945 × 16 = 15,120 bytes。
- Cube VB：576 bytes。
- Cube IB：72 bytes。
- Board VB：80 bytes。
- 每次有效 render：兩次 draw calls。
- 遊戲不需要 per-frame physics、GPU collision、compute、UAV 或 indirect draw。

這個 workload 很小；在未量測前，不能假定瓶頸是 vertex throughput、shader ALU、texture bandwidth、register pressure 或 CPU board lookup。

### 11.2 Reset 清零

Game reset 的清零量只有幾 KB 且低頻發生。標準 `memset` 是正確 baseline；不要為 1,890-byte board 或約 2 KB GameState 寫 x86_64 專用清零指令。若日後 profiling 顯示 reset latency 真是使用者可觀察瓶頸，先量測 reset 本身和其呼叫頻率，再檢查 compiler output/UCRT routine，而不是直接假設 AVX2/REP STOS 更快。

### 11.3 CPU/GPU profiling

CPU 使用 QPC 分段量測：
- game_step；
- NEXT-chain iteration / instance staging；
- Map + memcpy + Unmap；
- D3D draw submission；
- Present duration。

GPU 使用 timestamp query pair，並以同一個 `D3D11_QUERY_TIMESTAMP_DISJOINT` 的 Begin/End bracket 包住 timestamp pair；`Disjoint==FALSE` 且 Frequency>0 才換算 elapsed GPU time。timestamp query 不用 Begin/End，只用 End 發出 timestamp。結果未 ready 時 `GetData` 回傳 S_FALSE，延後數 frame 再讀，不 busy-wait、不每 frame Flush。disjoint 或 frequency 無效樣本丟棄。

報告至少包含 median、P95、sample count、warm-up、build type、OS、GPU/driver、resolution、vsync/display refresh。Present CPU duration 可能包括等待或 frame pacing；GPU timestamp 只量測 GPU commands 的時間，不能代替完整 frame latency、DWM composition 或 scanout latency。

### 11.4 不採用的優化

- 不使用 WRITE_NO_OVERWRITE append ring。
- 不使用 constant-buffer suballocation/SetConstantBuffers1。
- 不使用 ClearView/DiscardView，除非量測證明 full clear 是瓶頸且 capability/語意正確。
- 不使用 deferred context/command list；只有兩個 draw，額外記錄/提交成本可能反而增加。
- 不使用 compute shader、UAV、GPU collision/culling/indirect draw。
- 不用每個蛇節一個 mesh/resource/draw。
- 不用每 frame COM allocation。
- 不因為 D3D11.1 提供 optional method 就採用它。
- 不以單次 FPS、理論頻寬、指令數或 API call 數宣稱優化。

---

## 12. C ABI、檔案配置與 UCRT64 build

### 12.1 檔案配置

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

這是建議的新目錄配置；建立實際檔案時再逐一新增。本文不代表這些檔案已存在。

### 12.2 Header boundaries

- `game.h`：只 include `<stdbool.h>`、`<stdint.h>`；定義 Cell、16-bit board cell constants、Board/Game enums、GameState 與純 C API。不可 include Windows/D3D/DXGI。
- `math3d.h`：只定義 Vec3/Mat4 與純數學 API。
- `renderer_d3d11.h`：定義 COM-owning Renderer、GPU ABI structs、renderer functions。
- `main_win32.c`：定義 App、WndProc、QPC/message loop。
- `game.c`：只依賴 game.h 與必要 C 標準函式庫。
- `math3d.c`：只依賴 math3d.h、`<math.h>`。
- `renderer_d3d11.c`：D3D/DXGI/shader compile 與 GPU resources。
- `test_game.c`：純遊戲測試，不 include D3D/Windows headers。
- HLSL 是獨立 shader source，不由 GCC 當 C 編譯。

### 12.3 C COM calls

在 include D3D/DXGI COM interface headers 前定義 `COBJMACROS`。由於 Renderer 欄位型別是 `ID3D11Device1 *` 與 `ID3D11DeviceContext1 *`，所有 C macro 的前綴都必須對應這兩種實際 pointer type；例如：

```c
#define COBJMACROS
#include <windows.h>
#include <d3d11_1.h>
#include <dxgi1_2.h>
#include <d3dcompiler.h>

/* C-style COM macro call */
hr = ID3D11DeviceContext1_Map(
    context,
    (ID3D11Resource *)instance_vb,
    0,
    D3D11_MAP_WRITE_DISCARD,
    0,
    &mapped);

/* For other inherited methods use ID3D11Device1_* or
   ID3D11DeviceContext1_* macros to match the stored pointer types.
   Never use C++ member-call syntax in C. */
```

對 `ID3D11Buffer *` 傳給 `ID3D11Resource *` 參數時明確 cast。QueryInterface 使用明確 IID 與 `(void **)&typed_pointer`；不使用 `__uuidof`、`ComPtr` 或 C++ `IID_PPV_ARGS`。

### 12.4 Build environment

在 MSYS2 **UCRT64** shell 安裝 MinGW-w64 GCC：

```sh
pacman -S --needed mingw-w64-ucrt-x86_64-gcc
gcc --version
which gcc
```

所有 `.c` 以 `-std=c11` 編譯。Debug：`-O0 -g3 -Wall -Wextra -Wpedantic`；Release：`-O2 -DNDEBUG -Wall -Wextra -Wpedantic`。第一個正式 build 不加 `-ffast-math`，避免無必要地放寬浮點語意。

建議 target macros：`-D_WIN32_WINNT=0x0A00 -DUNICODE -D_UNICODE`。Unicode GUI entry 用 `wWinMain`，依 MinGW-w64 toolchain 使用 `-municode -mwindows`。常見 link set：

```sh
-ld3d11 -ldxgi -ld3dcompiler -luuid -luser32 -lm
```

只連結實際需要的 library；若 MinGW headers/import libs 或 IID symbols 在當前 MSYS2 套件版本有差異，依 linker error 核實，不得猜一個 library 名稱後宣稱可用。`gdi32` 只有在程式實際呼叫對應 GDI API 時才加入。

純 game tests 必須能獨立 build，不連結 D3D：

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic \
    -Iinclude src/game.c tests/test_game.c \
    -o build/test_game.exe
```

完整 GUI build 再編譯 Win32/D3D sources、連結 D3D/DXGI/UCRT 與 Win32 libs。Debug Layer 缺失時明確失敗，不靜默降級。

Runtime shader path 以 executable directory 為基準。完成後在乾淨 Windows 10/11 x64 確認 DLL dependency，不依賴 MSYS2 安裝目錄或 MSYS runtime DLL；系統 UCRT、D3D11、DXGI 等 Windows 元件仍然是執行環境必要條件。

---

## 13. 測試與驗收矩陣

### 13.1 16-bit board cell

- _Static_assert 拒絕 BOARD_CELLS > 16383，並允許 BOARD_CELLS == 16383。
- NEXT 與 berry_index 的 sentinel 16383/unset、index 0、最大合法 index 16382 均正確；不允許把 sentinel 當作 index。
- bit 0/bit 1/NEXT 欄位互不覆寫；更新 flags 保留 NEXT，更新 NEXT 保留 flags。
- 空格、非蛇格與 head 的 NEXT 必須為 sentinel；空 board 初始化後每個 word 應為 0xFFFC。
- 不得同時設定 SNAKE 與 BERRY。
- bounds check 在 index 計算與 board access 之前。
- 隨機 word encode/decode 與 reference model 對照。
- SNAKE count 等於 length；berry_index=sentinel 時 BERRY count 必須為 0，否則 berry_index < BOARD_CELLS、BERRY count 必須恰為 1，且該唯一 BERRY 格的 index 必須等於 berry_index。

### 13.2 NEXT-linked snake chain

- 起始 length=3，tail/body/head 遍歷順序正確。
- index 0 與最大合法 index 16382 的 NEXT 編碼正確。
- tail→head 遍歷恰好 length 節，最後抵達 head 且 head NEXT=sentinel。
- length=1 一般移動不留下 stale link。
- 長度 2 的一般移動。
- 90° 轉向與連續多次轉向。
- 非成長時 tail successor 先保存、舊 tail 清除。
- next cell 正好等於 tail 的允許情況，不形成 cycle。
- next cell 正好等於 body 中段時必須碰撞。
- growth 時 tail 不動、length 增 1。
- length=BOARD_CELLS 時合法 tail overwrite。
- active chain 無重複、相鄰距離正確；所有非蛇格 NEXT 均為 sentinel。

### 13.3 Game rules

- 四面牆。
- 禁止直接反向。
- 同 tick 多個方向事件符合 first-valid-input-wins。
- Berry 只會出現在 EMPTY 格。
- 吃 berry 後 board/chain/berry 更新順序正確。
- 最後一格被蛇佔用時 GAME_WON，不進入無限重抽。
- GAME_OVER/GAME_WON/PAUSED 不再執行移動。
- reset 完整重建初始狀態，revision 一定不同於 reset 前值（除保留的 0 invalid 值外）。
- 同 seed RNG 序列可重現；bounded 結果永遠在範圍內。

### 13.4 Differential / randomized tests

另寫獨立 reference model：測試專用簡單線性陣列（每次移動 shift 一格）而不是複製正式 NEXT-chain 演算法。對相同 seed 與方向輸入逐 tick 比較：
- status、direction、length；
- tail→head 完整 cell sequence；
- 所有 board states；
- berry_index 與 board BERRY flag；
- collision/win tick；
- reset 後狀態與 revision 行為。

用固定 seed 執行大量隨機合法方向序列。失敗時輸出 seed 和方向序列，確保可以重現。這是驗證 NEXT 編碼、tail exception、growth 等 corner cases 的關鍵測試。

### 13.5 Host tests

- QPC frequency、interval conversion、accumulator。
- 最多 catch-up ticks=4。
- pause/resume/minimize/restore 不產生 backlog movement。
- WM_SIZE 只設定 flag；ResizeBuffers 僅在主 loop。
- key autorepeat 不會反覆 toggle pause。
- close/init-failure/shutdown 路徑不 double Release。

### 13.6 Renderer/API tests

- 實際 Feature Level、adapter description、driver version 有 log。
- strict FL11_1 / explicit FL11_0 compatibility mode 行為正確。
- D3D11.1 Device1/Context1 QueryInterface 成功。
- shader compile、InputLayout、buffer/device/swapchain/RTV/DSV 建立失敗都能清理。
- Vertex/Index/Instance stride、offset、format、semantic 與 HLSL signature 一致。
- revision 不變時 instance VB Map 次數為 0；revision 改變時 Map/Unmap 各一次。
- Map 失敗不 Unmap、不更新 uploaded revision。
- 每 frame 只有 Board Draw 與 Cube DrawIndexedInstanced。
- Resize 前 ClearState/release all backbuffer references；反覆 resize 不累積 COM objects。
- minimize 不 Map/Draw/Present；restore 重新建 size resources/viewport 並 redraw。
- Present device-removed/reset 處理保留 HRESULT 並查 GetDeviceRemovedReason。
- Debug Layer/InfoQueue 無 resource hazard、invalid binding、buffer overrun、live object leak。

### 13.7 完成條件

- 純 C game tests、differential tests 全部通過。
- UCRT64 Debug 與 Release build 成功。
- Windows 10/11 x64 實機 device、swap chain、shaders、geometry 正常。
- 方向、碰撞、tail exception、成長、berry、pause、restart、win/lose、resize、minimize/restore 正確。
- 無每 tick heap allocation、無每 frame COM allocation、無 per-cube draw。
- 乾淨 Windows DLL dependency scan 無 MSYS2 runtime dependency。
- 有可重現 profiling baseline；未完成實測前不宣稱性能提升。

---

## 14. 手寫實作順序

1. 建立純 C `game.h` 與 `game.c`：16-bit board cell helpers、NEXT-linked snake chain、初始化/reset、方向 queue、step、berry/RNG。
2. 寫 16-bit cell encode/decode tests 與 NEXT-chain edge-case tests。
3. 寫線性 reference model 和 randomized differential tests；先完成全部 game core 測試。
4. 建立 `math3d.h/.c`，測 row-vector、look-at LH、orthographic LH。
5. 建立 Win32 App/WndProc/QPC message loop；此時不建立 D3D。
6. 建立 D3D11.1 Device、Feature Level validation、Device1/Context1 QI、DXGI factory/swap chain。
7. 建立 resize path、RTV/DSV、shutdown，再做靜態 board。
8. 建立 cube VB/IB、InputLayout、shaders、Scene CB，確認一個 cube。
9. 建立 dynamic instance VB、Map/WRITE_DISCARD/copy/Unmap 與兩次 draw。
10. 接入 GameState revision gate。
11. 開 Debug Layer、InfoQueue 與 lifetime checks。
12. 最後在目標 HD 4400 與其他目標裝置上量測 CPU/GPU/Present，才考慮 profiling 指出的額外優化。

---

## 15. 明確禁止的設計退化

- 不恢復 turn-run chain 作為正式路徑資料。
- 不讓 renderer/GPU buffer 成為遊戲狀態真實來源。
- board cell NEXT chain 是唯一蛇身拓撲來源；不得另存 Cell ring 或第二份正式蛇身路徑 cache。
- 不得恢復獨立 occupancy map；flags 與 NEXT 必須共存於單一 16-bit cell word。
- 不使用 C bit-field 定義 16-bit board cell layout；必須使用明確 mask/shift。
- 不略過 tail exception 的 growth 差異。
- 不使用全域 rand/srand 或 modulo-biased berry selection。
- 不用 REP STOS/SSE/AVX2 取代標準 memset，除非實測證明有必要且有可攜 fallback。
- 不在 WndProc 執行 simulation 或 D3D immediate-context work。
- 不混淆 Feature Level、runtime version 與 COM interface version。
- 不假設 WRITE_DISCARD 保留舊內容、絕對不阻塞、必定 renaming 或 zero-copy。
- 不在 ResizeBuffers 前留下任何 direct/indirect back-buffer reference。
- 不對 void-returning D3D methods 檢查 HRESULT。
- 不在 flip-discard 下依賴 back-buffer contents 跨 Present 保留。
- 不把 ReactOS/Wine/Mesa source 當作 Microsoft Windows/Intel UMD 的實作證據。
- 不因 D3D11.1 存在 optional API 就引入不需要的 feature。
- 不宣稱沒有測量過的 FPS、latency 或 throughput 改善。

---

## 16. 參考資料與引用邊界

以下為可公開查核的 API、toolchain、硬體及開源實作來源；本文以轉述為主，未將非中文原文當作直接引文。

### 16.1 Microsoft Direct3D / DXGI 與 C runtime

Microsoft Learn（頁面未列個人作者；發布者 Microsoft）：

1. **D3D11CreateDevice function (d3d11.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-d3d11createdevice  
   用途：Feature Level array、11_1 runtime 缺失時 E_INVALIDARG、adapter/DriverType 規則。

2. **ID3D11Device1 interface (d3d11_1.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11_1/nn-d3d11_1-id3d11device1  
   用途：Device1 為 base ID3D11Device 的擴充 COM interface。

3. **ID3D11DeviceContext1 interface (d3d11_1.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11_1/nn-d3d11_1-id3d11devicecontext1  
   用途：Context1 為 base ID3D11DeviceContext 的擴充 COM interface。

4. **ID3D11DeviceContext::Map method (d3d11.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-map  
   用途：mapped subresource pointer、Map 期間 GPU access 規則與 HRESULT。

5. **D3D11_MAP enumeration (d3d11.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_map  
   用途：WRITE_DISCARD 的舊內容 undefined 語意、WRITE_NO_OVERWRITE 使用限制。

6. **D3D11_USAGE enumeration (d3d11.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_usage  
   用途：DEFAULT/IMMUTABLE/DYNAMIC/STAGING resource usage。

7. **D3D11_BUFFER_DESC structure (d3d11.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_buffer_desc  
   用途：ByteWidth、Usage、BindFlags、CPUAccessFlags、MiscFlags、StructureByteStride。

8. **ID3D11DeviceContext::DrawIndexedInstanced method (d3d11.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-drawindexedinstanced  
   用途：instanced indexed draw 參數與 void return。

9. **IDXGIFactory2::CreateSwapChainForHwnd method (dxgi1_2.h)**  
   https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgifactory2-createswapchainforhwnd  
   用途：HWND swap chain 建立。

10. **DXGI flip model**  
    https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/dxgi-flip-model  
    用途：flip 與 bitblt presentation model 的 DWM/back-buffer 關係。

11. **IDXGISwapChain::Present method (dxgi.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-present  
    用途：SyncInterval、HRESULT、occlusion/device-removed/reset 回應。

12. **IDXGISwapChain::ResizeBuffers method (dxgi.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-resizebuffers  
    用途：ResizeBuffers 前釋放 back buffer 的 direct/indirect references。

13. **ID3D11Device::CheckFeatureSupport method (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-checkfeaturesupport  
    用途：檢查未來加入的 optional D3D feature support。

14. **ID3D11DeviceContext::ClearState method (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-clearstate  
    用途：將 context state 重設為 default，解除 resource/view bindings。

15. **D3D11_QUERY enumeration (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_query  
    用途：timestamp 與 timestamp-disjoint query。

16. **D3D11_QUERY_DATA_TIMESTAMP_DISJOINT structure (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_query_data_timestamp_disjoint  
    用途：GPU timestamp counter frequency 與 disjoint validity。

17. **ID3D11DeviceContext::GetData method (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-getdata  
    用途：非同步 query 結果與 S_FALSE 尚未 ready 的行為。

18. **ID3D11DeviceContext::UpdateSubresource method (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-updatesubresource  
    用途：將 CPU source data 複製至 non-mappable resource subresource；void return。

19. **D3DCompileFromFile function (d3dcompiler.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3dcompiler/nf-d3dcompiler-d3dcompilefromfile  
    用途：runtime HLSL compile。

20. **QueryPerformanceCounter function (profileapi.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/profileapi/nf-profileapi-queryperformancecounter  
    用途：host 高解析度 timing。

21. **memset, wmemset**  
    https://learn.microsoft.com/zh-tw/cpp/c-runtime-library/reference/memset-wmemset  
    用途：確認 memset 將目的 buffer 前 count bytes 設為指定值；不代表手寫特定指令一定更快。

22. **ID3D11Device::CreateBuffer method (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createbuffer  
    用途：immutable/dynamic buffer 建立與初始資料契約。

23. **ID3D11Device::CreateInputLayout method (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-createinputlayout  
    用途：InputLayout 依 compiled vertex-shader input signature 驗證 element descriptions。

24. **DXGI_SWAP_EFFECT enumeration (dxgi.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/dxgi/ne-dxgi-dxgi_swap_effect  
    用途：確認 `DXGI_SWAP_EFFECT_FLIP_DISCARD` 是正式列舉值。

25. **ID3D11Device::GetDeviceRemovedReason method (d3d11.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11device-getdeviceremovedreason  
    用途：取得 device removed/reset 後的具體 HRESULT 原因。

26. **MsgWaitForMultipleObjectsEx function (winuser.h)**  
    https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-msgwaitformultipleobjectsex  
    用途：message-aware wait，不以 busy-wait 等待 simulation tick。

### 16.2 MSYS2 / MinGW-w64

27. **Windows / MSYS2 (GCC)**，mingw-w64 project documentation（專案文件；未列個人作者）  
    https://www.mingw-w64.org/getting-started/msys2/  
    用途：MSYS2 UCRT64 環境及 `mingw-w64-ucrt-x86_64-gcc` 套件。

28. **MinGW-w64 `d3d11_1.h` header**，mingw-w64 contributors（header 未列單一作者；固定 commit）  
    https://github.com/mingw-w64/mingw-w64/blob/6542d6a5244316cc454e31947907e58b05ffb6a5/mingw-w64-headers/include/d3d11_1.h  
    用途：直接核對 `ID3D11Device1_*` 與 `ID3D11DeviceContext1_*` COBJMACROS（包括繼承自 base interface 的方法）及 C interface signatures。實際建置仍以 UCRT64 安裝的 header 版本為準。

### 16.3 ReactOS / Wine 相容層 source

29. **ReactOS, `dll/directx/wine/d3d11/device.c`**（檔案標頭列出 Henri Verbeet / CodeWeavers copyright；非 Microsoft source）  
    https://github.com/reactos/reactos/blob/aa58d0ff3de0e748917c83f99dd50919937ee83b/dll/directx/wine/d3d11/device.c  
    用途：查核相容層如何將 D3D11 Map type 轉交 WineD3D context/resource mapping；不作為 Windows UMD 內部實作證據。

30. **ReactOS, `dll/directx/wine/d3d11/utils.c`**（Wine 相容層 source）  
    https://github.com/reactos/reactos/blob/aa58d0ff3de0e748917c83f99dd50919937ee83b/dll/directx/wine/d3d11/utils.c  
    用途：查核 D3D11 map enum 到 WineD3D map flags 的對應。

31. **ReactOS, `dll/directx/wine/wined3d/resource.c`**（WineD3D resource implementation）  
    https://github.com/reactos/reactos/blob/aa58d0ff3de0e748917c83f99dd50919937ee83b/dll/directx/wine/wined3d/resource.c  
    用途：了解 WineD3D dynamic resource 與 mapping abstraction；不可推導 Microsoft driver 內部行為。

### 16.3.1 ReactOS/Wine D3D11 wrapper 與 resource mapping

以下均為 ReactOS repository 中 Wine D3D11 compatibility layer 的 source，屬於開源相容層證據，不是 Microsoft Windows runtime/Intel UMD source。固定版本以 ReactOS commit aa58d0ff3de0e748917c83f99dd50919937ee83b 為準：

32. **ReactOS, dll/directx/wine/d3d11/device.c**，Wine D3D11 device/context wrapper。  
    https://github.com/reactos/reactos/blob/aa58d0ff3de0e748917c83f99dd50919937ee83b/dll/directx/wine/d3d11/device.c  
    用途：CreateBuffer、CreateInputLayout、shader creation、Map/Unmap、IA/VS/PS/OM/RS state setters、DrawIndexedInstanced 與 ClearState 的 wrapper/委派路徑。

33. **ReactOS, dll/directx/wine/d3d11/buffer.c**，Wine D3D11 buffer implementation。  
    https://github.com/reactos/reactos/blob/aa58d0ff3de0e748917c83f99dd50919937ee83b/dll/directx/wine/d3d11/buffer.c  
    用途：D3D buffer object 與 WineD3D buffer/resource mapping 的實作邊界。

34. **ReactOS, dll/directx/wine/d3d11/utils.c**，Wine D3D11 utility conversions。  
    https://github.com/reactos/reactos/blob/aa58d0ff3de0e748917c83f99dd50919937ee83b/dll/directx/wine/d3d11/utils.c  
    用途：D3D11 map enum 與 WineD3D map flags 的轉換。

35. **ReactOS, dll/directx/wine/d3d11/shader.c**，Wine D3D11 shader objects。  
    https://github.com/reactos/reactos/blob/aa58d0ff3de0e748917c83f99dd50919937ee83b/dll/directx/wine/d3d11/shader.c  
    用途：D3D shader object 與下層 WineD3D shader object 的關係。

36. **ReactOS, dll/directx/wine/wined3d/resource.c**，WineD3D resource abstraction。  
    https://github.com/reactos/reactos/blob/aa58d0ff3de0e748917c83f99dd50919937ee83b/dll/directx/wine/wined3d/resource.c  
    用途：resource map/unmap 向 WineD3D context 委派的路徑。

### 16.4 Intel / Mesa / 同儕審查學術資料

37. **Intel® Core™ i5-4200U Processor Specifications**, Intel Corporation  
    https://www.intel.com/content/www/us/en/products/sku/75459/intel-core-i54200u-processor-3m-cache-up-to-2-60-ghz/specifications.html  
    用途：特定 Haswell SKU 的公開硬體規格；不代表所有 HD 4400 裝置配置相同。

38. **Intel Open Source Graphics Programmer’s Reference Manual (PRM) for the 2013 Intel® Core™ Processor Family; Volume 7: 3D Media GPGPU Engine (Haswell)**, Intel Corporation, dated 21 January 2014  
    https://cdrdv2-public.intel.com/690973/intel-gfx-prm-osrc-hsw-3d-media-gpgpu-engine_0.pdf  
    用途：Haswell VF/VS/CLIP/SF/WM 與 pixel backend 的硬體架構參照；不是 D3D11 Windows UMD 實作文件。

39. **Mesa Amber Branch**, Mesa Project  
    https://docs.mesa3d.org/amber.html  
    用途：i965 legacy driver branch 背景。

40. **Mesa Crocus source**, Mesa Project  
    https://gitlab.freedesktop.org/mesa/mesa/-/tree/main/src/gallium/drivers/crocus  
    用途：公開 Gallium Intel Gen7+ driver source，用來理解 Linux driver 的 draw/state preparation；不是 Windows D3D11 driver。

41. George Marsaglia, **“Xorshift RNGs,”** *Journal of Statistical Software*, 8(14), 1–6 (2003), published 4 July 2003, DOI: 10.18637/jss.v008i14.  
    https://www.jstatsoft.org/article/view/v008i14  
    https://doi.org/10.18637/jss.v008i14  
    JSS review policy: https://www.jstatsoft.org/authors  
    用途：同儕審查論文描述 xorshift RNG 類別及其 \\(2^k-1\\) 週期。本文對 `xorshift32` 的 bounded rejection mapping 是針對非零 32-bit state domain 的整數計數推導，不把該論文冒稱為本專案完整程式實作的驗證。

---

## 17. 最終決策

- 遊戲資料：**單一 16-bit board cell array（snake flag + berry flag + 14-bit direct NEXT index）**；berry 位置由 uint16_t berry_index 保存。
- Board 容量：`BOARD_CELLS <= 16383`，由 `_Static_assert` 編譯期強制；NEXT 與 berry_index 均以 0x3FFF 表示 unset，合法 index 為 0..16382。
- 棋盤：**35 × 27 矩形**，不強迫 2^n 正方形。
- Reset：整個純資料 GameState 使用標準 `memset` 清零，保留並遞增 render revision；不寫手工 x86 SIMD 清零。
- D3D：D3D11.1 runtime/interface；strict FL11_1，明確 opt-in FL11_0 compatibility。
- Instance upload：一個 dynamic VB、完整 staging list、revision-gated WRITE_DISCARD。
- Render：immutable mesh + instancing；每次實際 render 兩個 draw calls。
- Presentation：DXGI flip discard、Present(1,0)、完整重畫；不得把 Present latency 當 GPU time。
- GPU low-level 分析：以 Intel PRM 說明硬體 stage，以 Mesa/ReactOS/Wine source 解釋公開 driver/compatibility-layer 的概念邊界；不得冒稱已掌握 Windows Intel UMD 私有實作。
- 性能結論：所有優化需在目標 Windows/HD 4400 實機量測；未 build、未測試、未 profiling 前，不得宣稱性能提升。

本文件描述目標設計與驗收要求，不表示任何 C/HLSL/Makefile 已建立、編譯或通過測試。
