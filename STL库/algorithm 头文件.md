# <algorithm> 头文件

## 0. 开始之前：两个必须知道的概念

**1）引入头文件**

```cpp
#include<algorithm>
#include<vector>
using namespace std;
```

**2）区间写法：左闭右开**

`<algorithm>` 里的函数几乎都用「一个区间」作参数，写成 `(开始位置, 结束位置)`，包含开始、不包含结束。

对 `vector<int> a`：

- 整个数组：`a.begin(), a.end()`
- 前 3 个元素：`a.begin(), a.begin() + 3`
- 从下标 2 到末尾：`a.begin() + 2, a.end()`

对普通数组 `int a[n]`：整个数组写 `a, a + n`。

---

## 1. 排序 `sort`

```cpp
vector<int> a = {3, 1, 4, 1, 5};
sort(a.begin(), a.end());                  // 升序：1 1 3 4 5
sort(a.begin(), a.end(), greater<int>());  // 降序：5 4 3 1 1
```

自定义规则：写一个比较函数，返回 `true` 表示「x 应该排在 y 前面」。

```cpp
bool cmp(int x, int y) {
    return x > y;   // 大的在前
}
sort(a.begin(), a.end(), cmp);
```

时间复杂度 `O(n log n)`。

---

## 2. 反转 `reverse`

```cpp
vector<int> a = {1, 2, 3, 4, 5};
reverse(a.begin(), a.end());          // 5 4 3 2 1
reverse(a.begin(), a.begin() + 2);    // 只反转前 2 个：4 5 3 2 1
```

---

## 3. 查找 `find` 和计数 `count`

```cpp
vector<int> a = {3, 1, 4, 1, 5};

auto it = find(a.begin(), a.end(), 4);   // 找第一个等于 4 的位置
if (it != a.end()) {
    int idx = it - a.begin();            // 下标，这里是 2
}

int c = count(a.begin(), a.end(), 1);    // 1 出现的次数，这里是 2
```

要点：**没找到时返回 `a.end()`**，所以一定要和 `end()` 比较。

---

## 4. 最大最小值

```cpp
int x = max(3, 7);        // 7
int y = min(3, 7);        // 3

vector<int> a = {3, 1, 4, 1, 5};
int mx = *max_element(a.begin(), a.end());   // 5
int mn = *min_element(a.begin(), a.end());   // 1
```

`max_element` / `min_element` 返回的是「位置」，前面加 `*` 才是值；想要下标就减去 `a.begin()`。

---

## 5. 二分查找（数组必须已排序）

```cpp
vector<int> a = {1, 3, 3, 5, 7};   // 必须升序

bool ok = binary_search(a.begin(), a.end(), 5);   // 有没有 5：true

auto p = lower_bound(a.begin(), a.end(), 3);      // 第一个 >= 3 的位置
auto q = upper_bound(a.begin(), a.end(), 3);      // 第一个 >  3 的位置

int left = p - a.begin();    // 1
int right = q - a.begin();   // 3
int cnt = right - left;      // 3 的个数：2
```

记忆方法：`lower_bound` 是「不小于」，`upper_bound` 是「大于」。时间复杂度 `O(log n)`。

---

## 6. 去重 `unique`

`unique` 只能去掉**相邻**的重复元素，所以通常先排序。它不会真正缩短数组，要配合 `erase`：

```cpp
vector<int> a = {3, 1, 4, 1, 5, 3};
sort(a.begin(), a.end());                              // 1 1 3 3 4 5
a.erase(unique(a.begin(), a.end()), a.end());          // 1 3 4 5
```

这是固定写法，直接背下来即可。

---

## 7. 旋转 `rotate`

`rotate(first, middle, last)`：把 `middle` 变成新的开头，前后两段互换位置。

```cpp
vector<int> a = {1, 2, 3, 4, 5};
rotate(a.begin(), a.begin() + 2, a.end());   // 3 4 5 1 2（向左轮转 2 位）
```

---

## 8. 其他常用小工具

```cpp
swap(a[0], a[1]);                  // 交换两个值
fill(a.begin(), a.end(), 0);       // 全部填成 0
next_permutation(a.begin(), a.end());  // 变成下一个排列（全排列用）
```

求和不在 `<algorithm>`，在 `<numeric>`：

```cpp
#include<numeric>
int s = accumulate(a.begin(), a.end(), 0);   // 总和
```

---

## 9. 速查表

| 想做什么 | 函数 | 前提 |
| --- | --- | --- |
| 排序 | `sort(begin, end)` | 无 |
| 反转 | `reverse(begin, end)` | 无 |
| 找某个值 | `find(begin, end, x)` | 无，找不到返回 end |
| 数个数 | `count(begin, end, x)` | 无 |
| 最大/最小位置 | `max_element` / `min_element` | 无，要加 `*` 取值 |
| 二分 | `lower_bound` / `upper_bound` | 必须已排序 |
| 去重 | `unique` + `erase` | 通常先排序 |
| 旋转 | `rotate(first, middle, last)` | 无 |

---

## 10. 综合例题：轮转数组（ACM 模式）

**题目**：给定整数数组 `nums`，把元素向右轮转 `k` 个位置，`k` 非负。输入第一行是 `N` 和 `k`，第二行是 `N` 个整数；有多组数据，读到 EOF 结束。输出轮转后的数组。

**例子**：`nums = 1 2 3 4 5`，`k = 2`，结果是 `4 5 1 2 3`。

### 思路 A：三次 `reverse`

1. 整体反转：`5 4 3 2 1`
2. 反转前 `k` 个：`4 5 3 2 1`
3. 反转后 `N-k` 个：`4 5 1 2 3`

因为 `k` 可能比 `N` 大，先做 `k %= N`。

```cpp
#include<iostream>
#include<vector>
#include<algorithm>
using namespace std;

int main() {
    ios::sync_with_stdio(false);  // 加速输入输出
    cin.tie(nullptr);

    int n;
    long long k;
    while (cin >> n >> k) {
        vector<int> nums(n);
        for (int i = 0; i < n; i++) {
            cin >> nums[i];
        }

        k %= n;
        reverse(nums.begin(), nums.end());
        reverse(nums.begin(), nums.begin() + k);
        reverse(nums.begin() + k, nums.end());

        for (int i = 0; i < n; i++) {
            if (i) cout << " ";
            cout << nums[i];
        }
        cout << "\n";
    }
    return 0;
}
```

### 思路 B：一行 `rotate`

向右轮转 `k` 位，等价于让下标 `N-k` 的元素成为新的开头：

```cpp
k %= n;
rotate(nums.begin(), nums.begin() + (n - k), nums.end());
```

验证：`1 2 3 4 5`，`k = 2`，`N - k = 3`，下标 3 的元素是 4，所以结果从 4 开始：`4 5 1 2 3`。

### 这道题用到的知识点

- `reverse`：区间反转，写成左闭右开。
- `rotate`：直接实现轮转，两种做法效果相同。
- `k %= n`：数据范围里 `k` 可达 100000，可能大于 `N`，必须取余。
- `while (cin >> n >> k)`：读到 EOF 时 `cin` 读取失败（条件为 false），循环自动结束。

### 练习

1. 把题目改成「向左轮转 `k` 位」，用 `rotate` 怎么写？（提示：`middle` 直接用 `begin() + k`）
2. 读入数组后，先 `sort` 再去重，输出不重复的元素个数。
3. 读入数组，用 `lower_bound` 判断某个数是否存在。