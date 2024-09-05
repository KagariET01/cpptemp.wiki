# Reference

此表列舉所有函式庫的使用方法。  
若未特別說明，所有函式庫都使用 `ET01::` 命名空間。  
例如我想要使用 `BIT` 的class，則我可以寫
```cpp
ET01::BIT bit;
```

## 引入函式庫
```cpp
#include "ET01.hpp"
```

## exgcd 擴展歐幾里得演算法
file: `exgcd.cpp`

給入兩個數字 $a,b$ ，回傳最大公因數，及兩個數字 $x$ 和 $y$ 使得 $ax + by = \gcd(a, b)$。

### usage
```c++
ET01::exgcd(
	long long int a,
	long long int b
);
```
其中 `a` 和 `b` 是要求得最大公因數的兩個數字。  

### Returns
```cpp
std::pair<
	long long int,
	std::pair<
		long long int,
		long long int
	>
>
```
其中 `re.first` 為最大公因數，`re.second.first` 為 $x$，`re.second.second` 為 $y$。

### example
```cpp
auto re = ET01::exgcd(3, 5);
// re= {1, {-2, 1}}
```

## mod_1 模反元素
file: `exgcd.cpp`

給入兩數字 $a,n$ ，若對於 $mod\,n$ ，$a$有模反元素，則回傳 $a$ 的模反元素，否則回傳 `-1`。

### usage
```c++
ET01::mod_1(
	long long int a,
	long long int n
);
```
其中 `a` 和 `n` 代表要求 $a$ 對於 $mod\,n$ 的模反元素。

### Returns
```cpp
long long int
```
若該回傳值為 `-1` 表示 $a$ 對於 $mod\,n$ 沒有模反元素  
否則，該回傳值即為 $a^{-1}$ 對於 $mod\,n$。

### example
```cpp
auto re = ET01::mod_1(3, 5);
// re = 2
auto re2 = ET01::mod_1(2, 4);
// re2 = -1
```

## BIT 樹狀樹組
file: `BIT.cpp`

一個class，支援區間修改、區間查詢、單點修改、單點查詢。
