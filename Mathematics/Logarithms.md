# 对数

本笔记整理对数运算律、换底公式和常用恒等式。使用前必须满足 \(a>0\)、\(a\neq1\) 以及对数真数大于零等条件。

## 一、基础法则

假设 \( a > 0, a \neq 1 \)，且 \( M > 0, N > 0 \)：

### 积的对数

\[
\log_a(M \cdot N) = \log_a M + \log_a N
\]

对数将乘法运算转换为加法。

### 商的对数

\[
\log_a\left(\frac{M}{N}\right) = \log_a M - \log_a N
\]

对数将除法运算转换为减法。

### 幂的对数

\[
\log_a(M^n) = n \cdot \log_a M
\]

特别地，当 \(n=\frac12\) 时，\(\log_a\sqrt{M}=\frac12\log_a M\)。

### 根式法则

\[
\log_a(\sqrt[n]{M}) = \frac{1}{n} \log_a M
\]

## 二、换底公式

如果需要计算不同底数的对数，或者在对数式之间进行转换：

\[
\log_a b = \frac{\log_c b}{\log_c a}
\]
其中 \( a > 0, a \neq 1, b > 0, c > 0, c \neq 1 \)。

常用特例：

- \(\log_a b = \frac{1}{\log_b a}\)（需要 \(b\neq1\)）
- \(\log_{a^n}b = \frac{1}{n}\log_a b\)


## 三、常用推论与恒等式

1. \(\log_a 1 = 0\)
2. \(\log_a a = 1\)
3. 对数恒等式：\(a^{\log_a N}=N\)（其中 \(N>0\)）。
4. 指数与对数互换：\(\log_{a^m}(b^n)=\frac{n}{m}\log_a b\)。

## 四、应用示例

1. 计算：\(\log_2(4\times8)=\log_2 4+\log_2 8=5\)
2. 化简：\(\ln\frac{x}{y}=\ln x-\ln y\)
3. 求值：\(\log_3(9^4)=4\log_3 9=8\)
4. 换底：\(\log_2 5=\frac{\ln5}{\ln2}\)

**总结：** 对数运算的核心思想是**降级运算**——乘除变加减，乘方开方变倍数。
