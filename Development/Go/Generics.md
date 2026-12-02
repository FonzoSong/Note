# Go 泛型

泛型允许函数和类型在编译期接受类型参数，在保持类型安全的同时复用逻辑。

## 基本语法

```go
func Map[T, U any](items []T, convert func(T) U) []U {
    result := make([]U, 0, len(items))
    for _, item := range items {
        result = append(result, convert(item))
    }
    return result
}

numbers := []int{1, 2, 3}
labels := Map(numbers, strconv.Itoa)
```

## 类型约束

约束描述类型参数允许的操作。`any` 表示没有额外要求，任何类型都可使用。

```go
type Number interface {
    ~int | ~int64 | ~float64
}

func Sum[T Number](values []T) T {
    var total T
    for _, value := range values {
        total += value
    }
    return total
}
```

`~int` 表示底层类型为 `int` 的已定义类型也满足约束。

## comparable

`comparable` 是预声明约束，表示类型支持 `==` 和 `!=`：

```go
func Contains[T comparable](values []T, target T) bool {
    for _, value := range values {
        if value == target {
            return true
        }
    }
    return false
}
```

它只能用于类型参数约束，不能声明普通变量。并非所有可比较类型都适合作为 map 键的稳定身份；切片、map 和函数不满足 `comparable` 约束。

## 使用边界

- 多个类型确实共享同一算法时再使用泛型。
- 接口已经足够表达行为时，通常不必再引入类型参数。
- 约束应只包含实现所需的操作，避免无意义的过度泛化。
- 泛型实例化错误发生在编译期，便于发现类型不匹配，但不能替代运行时校验。
