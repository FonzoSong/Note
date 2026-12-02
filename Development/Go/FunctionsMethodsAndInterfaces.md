# Go 函数、方法与接口

函数是可执行代码，方法属于某个接收者类型，接口则描述一组方法签名。三者共同构成 Go 的过程抽象、类型行为和运行时分派方式。

## 函数

函数包含参数、返回值和函数体：

```go
func Add(a, b int) int {
    return a + b
}
```

函数值可以作为参数、返回值和字段，从而组合行为：

```go
type Handler func(string) error

func Run(value string, handler Handler) error {
    return handler(value)
}
```

## 方法

方法是带接收者的函数：

```go
type Counter struct {
    value int
}

func (c *Counter) Inc() {
    c.value++
}

func (c Counter) Value() int {
    return c.value
}
```

指针接收者可以修改原对象，值接收者操作副本。对于包含锁、切片头或需要保持一致地址的类型，应统一接收者风格，避免值复制造成语义错误。

## 接口

接口定义行为契约，类型只要实现全部方法就自动满足接口：

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type NamedReader interface {
    Reader
    Name() string
}
```

接口应尽量小，并由调用方定义所需行为。常见接口如 `io.Reader`、`io.Writer` 只包含一个方法，因此容易组合和替换。

## 动态分派与 nil

接口值由“动态类型 + 动态值”组成。以下情况可能看似为 `nil`，实际接口并不等于 `nil`：

```go
type MyError struct{}

func (*MyError) Error() string { return "boom" }

var err *MyError
var e error = err
fmt.Println(e == nil) // false
```

返回错误时若只声明具体指针变量，应显式返回 `nil`，否则可能产生非 nil 接口。

## 比较

| 维度 | 函数 | 方法 | 接口 |
| --- | --- | --- | --- |
| 本质 | 可执行代码 | 带接收者的函数 | 行为契约 |
| 声明 | `func F(...)` | `func (r T) M(...)` | `type I interface { ... }` |
| 实现方式 | 直接编写函数体 | 绑定到具体类型 | 其他类型隐式实现 |
| 调用方式 | 直接或通过函数值 | 通过类型实例 | 通过接口动态分派 |
| 主要用途 | 组合逻辑 | 定义类型行为 | 解耦与替换实现 |

接口值可比较，但如果动态值本身不可比较，比较操作会 panic。只有当动态类型和动态值均相同，两个接口值才相等。
