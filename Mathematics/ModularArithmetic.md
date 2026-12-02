# 模运算（Modular Arithmetic）简明指南

模运算（又称取模运算、同余运算）是数论和计算机科学中的基础工具。其核心思想是：**通过保留除法的余数，将整数映射到有限范围中，从而简化计算并体现周期性特性。**


## 一、基本定义

给定整数 `a` 与正整数 `m`（模数），模运算定义为：

$$
a \bmod m = r,\quad 0 \le r < m
$$

满足：

$$
a = qm + r
$$

示例：

- `7 mod 3 = 1`，因为 `7 = 2 × 3 + 1`
- `-7 mod 5 = 3`，因为 `-7 = -2 × 5 + 3`

> 不同编程语言对负数取模处理不同。确保结果非负的通用方法是：
>
> ```python
> r = (a % m + m) % m
> ```


## 二、同余关系

若整数 `a` 和 `b` 在模 `m` 下得到相同余数，则称它们**模 m 同余**：

$$
a \equiv b \pmod m
$$

等价于：

$$
m \mid (a - b)
$$

示例：
 `17 ≡ 5 (mod 6)`，因为 `17 - 5 = 12` 被 `6` 整除。

同余的性质：

- **自反性**：`a ≡ a (mod m)`
- **对称性**：若 `a ≡ b` 则 `b ≡ a`
- **传递性**：若 `a ≡ b` 且 `b ≡ c` 则 `a ≡ c`


## 三、模下四则运算

模运算支持加减乘幂，但**除法需要逆元**。

### 1. 加法

$$
(a + b) \bmod m = [(a \bmod m) + (b \bmod m)] \bmod m
$$

### 2. 减法

$$
(a - b) \bmod m = [(a \bmod m) - (b \bmod m) + m] \bmod m
$$

### 3. 乘法

$$
(a \times b) \bmod m = [(a \bmod m) \times (b \bmod m)] \bmod m
$$

### 4. 幂运算（快速幂）

$$
a^k \bmod m = [(a \bmod m)^k] \bmod m
$$

快速幂代码示例：

```cpp
ll fast_pow(ll a, ll b, ll MOD) {
    ll res = 1;
    a %= MOD;
    while (b > 0) {
        if (b & 1) res = (res * a) % MOD;
        a = (a * a) % MOD;
        b >>= 1;
    }
    return res;
}
```


## 四、除法与模逆元

模下没有直接除法。若要计算：

$$
\frac{a}{b} \bmod m
$$

需要：

$$
\frac{a}{b} \bmod m \equiv a \cdot b^{-1} \bmod m
$$

其中 `b^{-1}` 为模 `m` 下的逆元，满足：

$$
b \cdot b^{-1} \equiv 1 \pmod m
$$

逆元存在条件：

$$
\gcd(b, m) = 1
$$

### 求逆元方法

1. **扩展欧几里得算法**
2. **费马小定理**（`m` 是质数）：

$$
b^{-1} \equiv b^{m-2} \pmod m
$$


## 五、总结

模运算通过将整数映射到 `[0, m-1]` 范围内，实现：

- 周期性问题简化
- 避免数值溢出
- 支撑加密算法（RSA、ECC 等）
- 保证大数运算可计算性
