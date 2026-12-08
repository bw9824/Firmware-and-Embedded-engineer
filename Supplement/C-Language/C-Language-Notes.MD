# C 語言筆記

從基礎語法到指標、結構、動態記憶體與檔案處理的 C 語言整理，最後補上嵌入式面試常考的延伸主題，並附一章 C++ 入門。
原始內容整理自課本與練習題（文中「範例 x_y」「HW x_y」為課本範例／作業編號）。

> [!NOTE]
> 標記 ⚠️ 的地方是原筆記中**容易誤解或在現代 C 標準中已不建議**的寫法，已補上正確說明。

**目錄**

1. [基本概念](#1-基本概念)
2. [標頭檔與前置處理器](#2-標頭檔與前置處理器)
3. [程式結構](#3-程式結構)
4. [資料型態](#4-資料型態)
5. [輸入與流程控制](#5-輸入與流程控制)
6. [指標](#6-指標)
7. [結構、列舉與 typedef](#7-結構列舉與-typedef)
8. [動態記憶體配置](#8-動態記憶體配置)
9. [鏈結串列](#9-鏈結串列)
10. [檔案處理](#10-檔案處理)
11. [變數範圍與運算子觀念](#11-變數範圍與運算子觀念)
12. [多檔案專案](#12-多檔案專案)
13. [嵌入式面試延伸](#13-嵌入式面試延伸)
14. [C++ 入門](#14-c-入門)

---

## 1. 基本概念

| 單位 | 說明 |
| --- | --- |
| bit（位元） | 0 或 1 |
| byte（位元組） | 8 bits |
| KB / MB / GB | 2^10 / 2^20 / 2^30 bytes（嚴格來說這是 KiB / MiB / GiB，硬碟廠商的 KB 常指 10^3） |

- `int` 在一般 32/64 位元平台上是 **4 bytes**，範圍 -2^31 ～ 2^31-1。
  - ⚠️ C 標準只保證 `int` **至少 16 bits**；嵌入式（例如 8/16 位元 MCU）上可能只有 2 bytes。需要固定寬度時用 `<stdint.h>` 的 `int32_t`、`uint8_t`。
- **標頭檔（header file）**：放函式宣告、巨集、型別定義的檔案，讓多個 `.c` 檔共用。

---

## 2. 標頭檔與前置處理器

### 常用標頭檔

| 標頭檔 | 用途 | 例子 |
| --- | --- | --- |
| `<stdio.h>` | 標準輸入輸出 | `printf`、`scanf`、`EOF`、`fopen` |
| `<stdlib.h>` | 標準函式庫 | `malloc`、`free`、`rand`、`atoi`、`system` |
| `<string.h>` | 字串處理 | `strcpy`、`strlen`、`strcmp` |
| `<math.h>` | 數學函式 | `pow`、`sqrt` |
| `<time.h>` | 時間 | `time()` |
| `<stdint.h>` | 固定寬度整數 | `uint8_t`、`int32_t` |
| `<conio.h>` | 主控台輸入（**非標準，Windows/DOS 限定**） | `getch`、`getche` |
| `<fcntl.h>`、`<io.h>`、`<sys/stat.h>` | 無緩衝區檔案處理（`<io.h>` 為 Windows 限定） | `open`、`read`、`write`（範例 12_5） |

自訂標頭檔用雙引號：`#include "area.h"`（範例 8_28），編譯器會先在目前資料夾找，所以 `.h` 要和程式放在同一個資料夾（或另外設定 include 路徑）。

### `#define` 巨集

```c
#define PI 3.14                 // 常數巨集：用到 PI 的地方都會被替換成 3.14
#define SQUARE(x) ((x) * (x))   // 函式型巨集（範例 8_24）
```

- 巨集在**編譯前**做純文字替換，不佔變數的記憶體。
- **巨集 vs 函式**：

  | | 巨集 | 函式 |
  | --- | --- | --- |
  | 速度 | 快（沒有呼叫成本） | 較慢（要 call / return） |
  | 程式大小 | 每次使用都展開，程式變大 | 只有一份 |
  | 型別檢查 | 沒有 | 有 |

- ⚠️ 參數和整個式子都要加括號：`#define SQUARE(x) x*x` 遇到 `SQUARE(1+2)` 會展開成 `1+2*1+2 = 5`。也要避免 `SQUARE(i++)` 這種有副作用的參數（`i` 會被加兩次）。
- `#undef 名稱`：取消之後的 `#define`。

### 條件編譯

```c
#ifdef DEBUG            // DEBUG 有被 #define 過才編譯這段
    printf("debug\n");
#elif defined(TEST)
    printf("test\n");
#else
    printf("release\n");
#endif                  // 每個 #if / #ifdef 都要對應一個 #endif
```

常見用途：除錯訊息開關、不同平台的程式碼、標頭檔防止重複引入（include guard，見[第 12 節](#12-多檔案專案)）。（範例 13_5、13_7）

---

## 3. 程式結構

### 主函式

```c
#include <stdio.h>

int main(void)      // int：main 回傳整數給作業系統；void：不接受參數
{
    printf("Hello\n");
    return 0;       // 0 代表程式正常結束
}
```

- `system("pause")`：讓 Windows 主控台視窗執行完不要馬上關閉（Windows 限定，正式程式不建議用）。

### 副函式與函式原型

函式若寫在 `main()` 之後，必須先在前面宣告**函式原型（prototype）**：

```c
int add(int a, int b);      // 原型：回傳型態 函式名稱(參數型態 名稱, ...);

int main(void) { return add(1, 2); }

int add(int a, int b) { return a + b; }
```

保險起見，原型和函式定義的寫法保持一致。

---

## 4. 資料型態

### 字元與字串

- 字元用單引號 `'a'`，字串用雙引號 `"a"`（字串結尾會自動加上 `'\0'`）。

```c
char ch1 = 'a';
char ch2 = 97;                       // 和 'a' 一樣，97 是 'a' 的 ASCII 碼
printf("%c %d\n", ch1, ch1);         // 輸出：a 97
```

- 跳脫字元：`\n`（換行）、`\"`（雙引號）、`\\`（反斜線）、`\0`（字串結尾）。
- 宣告字串時陣列大小要 **字元數 + 1**（留給 `'\0'`）：`char name[10];` 最多放 9 個字元。
- 多個字串：`char names[3][10];`（3 個字串，每個最多 9 字元）。
- 複製字串要用 `strcpy(dest, src)`，不能直接 `dest = src`。

**字串輸入輸出：**

| 函式 | 說明 |
| --- | --- |
| `scanf("%s", name);` | 讀到空白就停止。⚠️ 陣列名稱本身就是位址，**不用加 `&`** |
| `scanf("%[^\n]", str);` | 讀整行（含空白），直到換行 |
| `fgets(str, sizeof(str), stdin);` | ✅ 推薦：讀整行並限制長度，會保留換行字元 |
| `gets(str);` | ⚠️ 不檢查長度、容易緩衝區溢位，**C11 已移除**，請改用 `fgets` |
| `puts(str);` | 輸出字串並自動換行 |

**字元輸入輸出：**

| 函式 | 需要按 Enter | 輸入顯示在螢幕 | 備註 |
| --- | --- | --- | --- |
| `getchar()` / `putchar(c)` | 是 | 是 | 標準函式 |
| `getche()` | 否 | 是 | `<conio.h>`，非標準 |
| `getch()` | 否 | 否 | `<conio.h>`，非標準（範例 4_21、4_22） |

**輸入緩衝區殘留的換行（範例 4_18）**：`scanf("%d", &n);` 之後按下的 Enter 會留在緩衝區，下一個 `scanf("%c", &c);` 會直接讀到 `'\n'`。

- ✅ 解法：在 `%c` 前加一個空白 `scanf(" %c", &c);`，跳過所有空白字元。
- ⚠️ `fflush(stdin)` 在 C 標準中是**未定義行為**，只有部分編譯器（如 MSVC）支援，不建議使用。

### 位元欄位（bit-field）

節省記憶體，常用在暫存器或通訊封包格式（範例 15_4）：

```c
struct flags {
    unsigned int ready : 1;     // 只佔 1 bit，值 0~1
    unsigned int mode  : 7;     // 佔 7 bits，值 0~127
} f = {1, 5};
```

⚠️ 位元欄位在記憶體中的排列順序由編譯器決定，**跨平台不可攜**，嵌入式驅動程式通常改用遮罩與位移操作（見[第 13 節](#13-嵌入式面試延伸)）。

### 浮點數

```c
float  num1 = 4.56E-3F;              // 0.00456，F 表示 float（4 bytes），不加 F 預設是 double（8 bytes）
double num2 = 123.456789012345;
printf("num2=%16.12f\n", num2);       // 總寬度 16 個字元（含小數點、正負號），小數點後 12 位（四捨五入）

float i = -1.34F;
printf("i=%+05.1f\n", i);             // 輸出 i=-01.3：+ 一律顯示正負號，0 用 0 補滿寬度 5
```

- 讀 `double` 要用 `scanf("%lf", &num);`；`printf` 輸出 `double` 用 `%f` 即可。

### 型態轉換

```c
float num1 = 3.988F;
int n1 = (int)num1;    // 強制轉型：小數部分直接捨去（往 0 截斷），n1 = 3
```

### 陣列

```c
int a[5] = {1, 2, 3, 4, 5};   // 一維陣列，索引 0~4
int m[2][3];                  // 2 列 3 行，從 m[0][0] 開始
```

- ⚠️ C **不檢查陣列邊界**：寫到 `a[5]` 編譯器不會報錯，但會改寫到其他記憶體，屬於未定義行為，是很常見的 bug 來源。
- 陣列當參數傳進函式時，傳的是**第一個元素的位址**（不是整個陣列的複製），所以函式內修改陣列會直接改到原本的資料（範例 9_16、9_19）。

```c
void setZero(int arr[], int n)   // 等同 int *arr
{
    for (int i = 0; i < n; i++)
        arr[i] = 0;              // 會改到呼叫端的陣列
}
```

---

## 5. 輸入與流程控制

### 輸入

```c
scanf("%d", &num);     // & 取得變數的位址，scanf 才能把輸入值寫進去
scanf("%lf", &d);      // double 要用 %lf
```

### 條件判斷

```c
max = (a > b) ? a : b;          // 三元運算子：條件成立取 a，否則取 b（範例 6_9）

switch (option) {               // （範例 6_11）
    case 1:
        printf("one\n");
        break;                  // 沒有 break 會一路往下執行（fall-through）
    case 2:
        printf("two\n");
        break;
    default:                    // 類似 if-else 最後的 else
        printf("other\n");
}
```

### 迴圈

| 迴圈 | 使用時機 |
| --- | --- |
| `for (初始值; 條件; 增減量)` | 知道要跑幾次 |
| `while (條件)` | 不知道次數，先判斷再執行 |
| `do { ... } while (條件);` | 至少執行一次，再判斷 |

- `break`：跳出整個迴圈；`continue`：跳過這一輪剩下的程式，回到迴圈開頭。
- 注意變數在迴圈內外的值變化，以及迴圈結束時計數器的最終值。

---

## 6. 指標

**指標就是「存放記憶體位址的變數」**，每個位址都是唯一的。

**用途**：有效率地處理陣列和字串、在函式中修改呼叫端的變數、建立複雜資料結構（鏈結串列、二元樹）、動態配置記憶體（`malloc()`）、檔案處理（`fopen()` 回傳 `FILE *`）。

### 基本操作

```c
int num = 5;
int *ptr = &num;                          // ptr 存放 num 的位址
printf("%d %p %p\n", *ptr, (void *)ptr, (void *)&ptr);
// *ptr  → num 的值（5）
// ptr   → num 的位址
// &ptr  → ptr 自己的位址
```

![指標示意圖：雙重指標 ptr* 存放 ptr 的位址 1200，ptr 存放 num 的位址 1460，num 的值為 5](images/ptr_diagram.jpg)

> 上圖：`num` 存在位址 1460、值為 5；`ptr` 存在位址 1200、內容是 1460（指向 `num`）；雙重指標存在位址 1000、內容是 1200（指向 `ptr`）。

### 指標運算

- `ptr + 1` 會前進 **`sizeof(*ptr)` 個 bytes**，不是 1 個 byte。`int *` 加 1 前進 4 bytes（假設 `int` 為 4 bytes），`char *` 加 1 前進 1 byte。

### 陣列與指標

陣列名稱在大部分情況下會轉成**指向第一個元素的指標**（但陣列名稱本身不能被重新指定）：

```c
int a[3] = {10, 20, 30};
printf("%d %d %p %p\n", a[0], *(a + 0), (void *)&a[0], (void *)(a + 0));   // 前兩個值相同、後兩個位址相同（範例 10_14）

int *p = a;            // p 指向 a[0]（範例 10_18）
for (int i = 0; i < 3; i++)
    printf("%d ", *(p + i));   // 等同 a[i]，可用來依序存取陣列（範例 10_16）
```

- ⚠️ `sizeof(a)` 是整個陣列的大小（12 bytes），但陣列傳進函式後只剩指標，`sizeof` 會變成指標大小。

### 指標當函式參數 / 回傳值

```c
void swap(int *x, int *y)          // 不用回傳，直接改呼叫端的變數
{
    int t = *x;
    *x = *y;
    *y = t;
}

int *max(int *p1, int *p2)         // 回傳指標的函式（範例 10_10），記得先宣告原型
{
    return (*p1 > *p2) ? p1 : p2;
}
```

- ⚠️ C **只有傳值（call by value）**，所謂「傳址」其實是把「位址這個值」傳進去。
- ⚠️ 不要回傳區域變數的位址，函式結束後那塊記憶體就失效了。

### 字元指標與字串（範例 10_19）

```c
char *ptr = "Hello";     // ptr 指向唯讀的字串常數
puts(ptr + 1);           // 輸出 ello

char name[] = "Hello";   // 陣列：內容是一份可修改的複本
name[0] = 'J';           // ✅ 可以
// ptr[0] = 'J';         // ⚠️ 未定義行為：字串常數不能修改
// name = "World";       // ⚠️ 編譯錯誤：陣列名稱不能重新指定
```

### 雙重指標

- 用途：在函式中修改呼叫端的「指標本身」（例如鏈結串列的 `insert(Node **head)`）、二維陣列。
- 二維陣列 `num[m][n]` 的元素可以寫成 `*(*(num + i) + j)`，等同 `num[i][j]`：

```c
printf("%d\n", *(*(num + i) + j));
```

---

## 7. 結構、列舉與 typedef

### 結構（struct）：把不同型態的資料包在一起

```c
struct student {
    char name[20];
    int  score;
} s1 = {"Amy", 90};

printf("%s %d\n", s1.name, s1.score);          // 用 . 存取成員
scanf("%d", &s1.score);
```

**巢狀結構（範例 11_5）**：

```c
struct date { int year, month; };
struct person {
    char name[20];
    struct date birth;
} p = {"Bob", {2000, 5}};

printf("%d\n", p.birth.year);                  // 一層一層用 . 存取
```

**結構陣列（範例 11_7）**：`struct student cls[30];`，用 `cls[i].score` 存取。

**結構指標（範例 11_8、11_9）**：用 `->` 取代 `.`

```c
struct student *ptr = &s1;
printf("%d\n", ptr->score);                    // 等同 (*ptr).score

struct student *arr = cls;                     // 陣列名稱轉成指向 cls[0] 的指標
printf("%d\n", (arr + i)->score);              // 等同 cls[i].score
```

**結構當函式參數（範例 11_10～11_12）**：`void print(struct student s[], int n);`，結構定義要寫在 `main()` 之外，函式才看得到。

- 傳整個結構是**複製一份**（傳值），結構很大時改傳指標 `const struct student *s` 比較有效率。

### 列舉（enum）（範例 11_14）

```c
enum color { RED, GREEN, BLUE };   // 預設 RED = 0，之後依序 +1
enum color c = GREEN;              // c 的值是 1
```

### typedef（範例 11_15）

```c
typedef unsigned char  uint8;
typedef struct student Student;    // 之後可以直接寫 Student s;
```

**`typedef` vs `#define`**：`typedef` 是編譯器處理的**型別別名**，`#define` 是前置處理器的**文字替換**。兩者在指標上差異最明顯：

```c
#define PINT int *
typedef int *pint;

PINT a, b;   // 展開成 int *a, b;  → b 只是 int
pint c, d;   // c、d 都是 int *
```

---

## 8. 動態記憶體配置

```c
#include <stdlib.h>

int n = 3;
int *ptr = malloc(n * sizeof(int));    // 向系統要 3 個 int 的空間
if (ptr == NULL) {                     // ⚠️ 一定要檢查是否配置失敗
    return 1;
}

ptr[n - 1] = 10;                       // 等同 *(ptr + n - 1)，和陣列指標一樣使用（範例 14_1）

free(ptr);                             // 用完一定要歸還，否則會 memory leak
ptr = NULL;                            // 避免變成 dangling pointer
```

- 結構也可以動態配置（範例 14_2）：`struct student *s = malloc(sizeof(struct student));`
- 在 C 中 `malloc` 回傳 `void *`，**不需要強制轉型**；C++ 才需要寫 `(int *)malloc(...)`。

| 函式 | 說明 |
| --- | --- |
| `malloc(size)` | 配置空間，內容**未初始化** |
| `calloc(n, size)` | 配置空間並**全部清為 0** |
| `realloc(ptr, size)` | 調整大小，可能搬到新位置（要用暫存指標接，失敗時原本的才不會遺失） |
| `free(ptr)` | 釋放空間 |

---

## 9. 鏈結串列

把一個個節點用指標串起來，插入、刪除不需要搬移資料（範例 14_3、14_5；HW 14_10）。

```c
struct node {
    int data;              // 節點資料
    struct node *next;     // 下一個節點的位址
};

struct node a, b, c;
a.data = 1;  a.next = &b;
b.data = 2;  b.next = &c;
c.data = 3;  c.next = NULL;    // 最後一個節點指向 NULL

struct node *ptr = &a;         // 從第一個節點開始走訪
while (ptr != NULL) {
    printf("%d at %p\n", ptr->data, (void *)ptr);
    ptr = ptr->next;
}
```

**插入節點**：要先找到插入位置的**前一個**節點，再修改指標（HW 14_10）：

```c
NODE *node = searchNode(first, 38);   // 找到資料為 38 的節點
insertNode(node, 92);                 // 在它後面插入 92

void insertNode(NODE *prev, int value)
{
    NODE *newNode = malloc(sizeof(NODE));
    newNode->data = value;
    newNode->next = prev->next;       // 1. 新節點先接上後面
    prev->next = newNode;             // 2. 前一個節點再指向新節點（順序不能反）
}
```

---

## 10. 檔案處理

**流程**：① 開檔並檢查是否成功 → ② 讀寫直到檔案結尾 → ③ 處理資料 → ④ 關檔

### 有緩衝區（標準 I/O，推薦）

```c
FILE *fptr = fopen("data.txt", "r");   // 模式：r 讀取、w 覆寫、a 附加（文字檔）；加 b 為二進位檔，如 "rb"
if (fptr == NULL) {                    // 回傳 NULL 代表開檔失敗
    printf("open failed\n");
    return 1;
}

int ch;                                // ⚠️ 用 int 接 getc，才能正確判斷 EOF
while ((ch = getc(fptr)) != EOF)       // 一次讀一個字元（範例 12_1）
    putchar(ch);

fclose(fptr);                          // 用完一定要關檔
```

| 讀寫方式 | 讀取 | 寫入 | 範例 |
| --- | --- | --- | --- |
| 字元 | `ch = getc(fptr)`，到結尾回傳 `EOF` | `putc(ch, fptr)` | 12_1、12_2 |
| 字串（一行） | `fgets(buf, sizeof(buf), fptr)`，最多讀 `sizeof(buf)-1` 個字元，到結尾回傳 `NULL` | `fputs(buf, fptr)` | HW 12_3、12_2 |
| 區塊（二進位） | `n = fread(buf, sizeof(char), count, fptr)`，回傳實際讀到的個數 | `fwrite(buf, sizeof(char), count, fptr)`，`count` 要設準，否則會寫入亂碼 | 12_3、12_4 |

- ⚠️ `while (!feof(fptr))` 是常見錯誤寫法：`feof` 要在讀取**失敗之後**才會變成真，容易多處理一次最後的資料。建議直接用讀取函式的回傳值判斷（範例 12_4）。

### 無緩衝區（低階 I/O）

POSIX／Windows 的系統呼叫介面，需要 `<fcntl.h>`、`<sys/stat.h>`（Windows 另需 `<io.h>`）（範例 12_5）：

```c
int in  = open("in.txt", O_RDONLY | O_TEXT);     // O_TEXT 為 Windows 限定
int out = creat("out.txt", S_IWRITE);            // 建立可寫入的檔案
if (in != -1 && out != -1) {                     // 回傳 -1 代表失敗
    char buffer[512];
    int bytes;
    while ((bytes = read(in, buffer, sizeof(buffer))) > 0)   // 讀到 0 代表檔案結尾
        write(out, buffer, bytes);
    close(in);
    close(out);
}
```

### 其他常用函式

```c
srand(time(NULL));                  // 用目前時間當亂數種子，每次執行的亂數才會不同
int a = rand() % 64 + 1;            // 1~64 的亂數；公式：rand() % (最大 - 最小 + 1) + 最小

char str[12];
snprintf(str, sizeof(str), "%d", a);   // int → 字串（✅ 標準寫法；_itoa 是 Windows 限定）
a = atoi(str);                         // 字串 → int（HW 12_11 讀取文件中的數字）
```

---

## 11. 變數範圍與運算子觀念

### 遞增運算子

```c
int a = 5;
int x = a++;   // 後置：先取值再加 1 → x = 5，a = 6
int y = ++a;   // 前置：先加 1 再取值 → y = 7，a = 7（範例 5_5）
```

- 單獨一行 `a++;` 和 `++a;` 效果相同，現代編譯器對 `int` 產生的程式碼也一樣。
- 複合指定：`a += b` 等同 `a = a + b`；`a /= b--` 是先 `a = a / b`，再 `b = b - 1`。
- ⚠️ 不要在同一個運算式裡對同一個變數修改兩次，例如 `i = i++ + ++i;` 是未定義行為。

### 變數的範圍與生命週期

| 種類 | 宣告位置 | 範圍 | 生命週期 | 範例 |
| --- | --- | --- | --- | --- |
| 區域變數 | 函式內 | 只在該函式（區塊）內 | 函式結束就消失 | 8_16 |
| 全域變數 | 所有函式外 | 整個檔案（加 `extern` 可跨檔） | 程式執行期間 | 8_15 |
| 靜態區域變數 | 函式內加 `static` | 只在該函式內 | **程式執行期間**，值會保留到下次呼叫 | — |
| 靜態全域變數 | 函式外加 `static` | **只在這個檔案內**（隱藏給其他檔案） | 程式執行期間 | — |

- 區域變數和全域變數同名時，函式內使用的是**區域變數**（區域變數會遮蔽全域變數，範例 8_19）。

```c
void counter(void)
{
    static int count = 0;   // 只初始化一次
    count++;
    printf("%d\n", count);  // 連續呼叫三次會輸出 1、2、3
}
```

### const

```c
const double pi = 3.14;    // 宣告後不能修改
```

**`const` vs `#define`**：`const` 是有型別的變數，編譯器會做型別檢查、除錯時看得到名稱；`#define` 只是文字替換。

### goto（範例 6_13）

```c
retry:
    /* ... */
    if (error) goto retry;    // 跳回標籤位置
```

一般程式碼盡量少用，但在 C 的錯誤處理中常用 `goto cleanup;` 統一釋放資源。

---

## 12. 多檔案專案

大型程式會拆成多個 `.c` / `.h` 檔（範例 13_2、13_3）：

```c
/* area.h */
#ifndef AREA_H          // include guard：避免同一個標頭檔被重複引入
#define AREA_H

extern int unit;        // extern：宣告「這個全域變數定義在別的檔案」
double circle(double r);

#endif
```

```c
/* area.c */
#include "area.h"
int unit = 1;           // 真正的定義只能有一份
double circle(double r) { return 3.14159 * r * r * unit; }
```

```c
/* main.c */
#include <stdio.h>
#include "area.h"
int main(void) { printf("%f\n", circle(2.0)); return 0; }
```

- 在 Dev-C++ 中：新增專案（Console Application、C 專案）→ 儲存主程式 → 在專案中新增檔案存放副程式，`.dev` 是整個專案的設定檔。
- 用指令列編譯：`gcc main.c area.c -o app`。

---

## 13. 嵌入式面試延伸

原筆記沒有涵蓋、但韌體／嵌入式面試幾乎必考的主題。詳細題型見〈[Embedded Firmware Engineer 面試準備攻略](../../Embedded%20Firmware%20Engineer%20面試準備攻略.md)〉第 3 節。

### volatile

告訴編譯器「這個變數可能在程式之外被改變」，**每次都要從記憶體重新讀取**，不能最佳化掉。

```c
volatile uint32_t *const STATUS_REG = (uint32_t *)0x40021000;   // 硬體暫存器
volatile int flag = 0;                                           // 會被 ISR 修改的變數

while (flag == 0) { }   // 沒有 volatile，編譯器可能把它最佳化成無窮迴圈
```

使用時機：硬體暫存器、被中斷服務程式（ISR）修改的全域變數、多執行緒共用的旗標（⚠️ `volatile` 不保證原子性，多執行緒仍要用 lock 或 atomic）。

### const 與指標的組合

| 宣告 | 意思 |
| --- | --- |
| `const int *p` | 指向的**內容**不能改，指標可以改指別處 |
| `int *const p` | **指標**不能改，內容可以改 |
| `const int *const p` | 兩者都不能改 |

訣竅：從變數名稱往左讀，`const` 修飾它左邊最近的東西（在最左邊時修飾右邊）。

### 位元操作

```c
reg |=  (1U << n);     // 第 n 個 bit 設為 1（set）
reg &= ~(1U << n);     // 第 n 個 bit 清為 0（clear）
reg ^=  (1U << n);     // 第 n 個 bit 反轉（toggle）
bit = (reg >> n) & 1U; // 讀取第 n 個 bit

/* 修改某個欄位：先清掉再寫入 */
reg = (reg & ~(0x7U << 4)) | ((value & 0x7U) << 4);   // bits[6:4] = value
```

### 程式的記憶體配置

| 區段 | 放什麼 |
| --- | --- |
| `.text` | 程式碼、字串常數（通常唯讀，嵌入式上常放在 Flash） |
| `.data` | 有初始值的全域／static 變數 |
| `.bss` | 未初始化（或初始化為 0）的全域／static 變數，開機時清為 0 |
| Heap | `malloc` 配置的空間，往高位址成長 |
| Stack | 區域變數、函式參數、回傳位址，往低位址成長 |

### Endianness（位元組順序）

`uint32_t x = 0x12345678;` 在記憶體中：

| 位址 | +0 | +1 | +2 | +3 |
| --- | --- | --- | --- | --- |
| Little-endian（x86、多數 ARM） | 78 | 56 | 34 | 12 |
| Big-endian（網路位元組順序） | 12 | 34 | 56 | 78 |

```c
int is_little_endian(void)
{
    uint32_t x = 1;
    return *(uint8_t *)&x == 1;
}
```

### 函式指標

```c
int add(int a, int b) { return a + b; }

int (*op)(int, int) = add;     // 指向「接收兩個 int、回傳 int」的函式
int r = op(2, 3);              // r = 5

typedef void (*isr_t)(void);   // 中斷向量表、callback、狀態機常用
```

### union

所有成員**共用同一塊記憶體**，大小等於最大的成員。常用來以不同方式解讀同一份資料：

```c
union reg32 {
    uint32_t value;
    uint8_t  bytes[4];
};
```

### sizeof 與結構對齊（padding）

```c
struct A { char c; int i; char d; };   // 通常是 12 bytes：c(1) + pad(3) + i(4) + d(1) + pad(3)
struct B { int i; char c; char d; };   // 通常是 8 bytes：把大的成員放前面可以減少 padding
```

---

## 14. C++ 入門

### 標頭檔

| C++ | 說明 |
| --- | --- |
| `#include <iostream>` | 輸入輸出串流（`cin`、`cout`） |
| `#include <cstdlib>` | 等同 C 的 `<stdlib.h>` |
| `#include <cstring>` | 等同 C 的 `<string.h>`（`strcpy()`） |
| `using namespace std;` | 使用 `std` 命名空間，不用每次寫 `std::cout` |

### 資料型態

- `bool choice = true;`：值只有 `true`（1）和 `false`（0），可直接用在 `if()` 判斷（範例 16_2）。C 語言從 C99 起也可以 `#include <stdbool.h>` 使用 `bool`。

### C++ 和 C 的主要差異

- **函式多載（overloading）**：相同名稱的函式可以因參數型態或數量不同而同時存在（範例 16_5）。
- **封裝（encapsulation）**：`class` 把資料和相關的函式包在一起，可以用 `private` 隱藏內部資料（範例 16_8）。
- **型別轉換更嚴格**：例如 `void *` 不能自動轉成其他指標型態，`malloc` 回傳值必須強制轉型（C 不需要）。
- 另有參考（reference）、`new` / `delete`、繼承、範本（template）等 C 沒有的功能。

### 輸入輸出

```cpp
cout << ch << " 是字元" << endl;   // 依序輸出；endl 換行並清空緩衝區
int x;
cin >> x;                          // 從鍵盤讀取整數
```

### class（C 結構 struct 的擴充版）

由 class 建立出來的變數稱為**物件（object）**。

```cpp
class Rect {
private:                         // 只有類別自己的成員函式能存取（範例 16_14）
    int w, h;
public:                          // 外部可以存取
    Rect(int width, int height)  // 建構子（constructor）：建立物件時自動呼叫，用來初始化（範例 16_16）
        : w(width), h(height) {}

    Rect() : w(1), h(1) {}       // 沒有參數的建構子

    int area() { return w * h; }
};

int main()
{
    Rect r1(3, 4);               // 呼叫 Rect(int, int)
    Rect r2;                     // 呼叫 Rect()，注意不要寫成 Rect r2();
    cout << r1.area() << endl;   // 12
}
```

- `private` 成員只能透過同一個 class 的 `public` 函式來讀取或修改，避免外部直接改壞資料。
