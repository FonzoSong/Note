# Go

记录 Go 语言的类型系统、并发、内存结构和工程实践。代码示例以当前稳定版 Go 语法为准。

## 文档

| 文档 | 内容 |
| --- | --- |
| [数组与切片](Arrays.md) | 值类型、底层数组、长度、容量与扩容 |
| [并发](Concurrency.md) | Goroutine、Channel、关闭、取消与数据竞争 |
| [函数、方法与接口](FunctionsMethodsAndInterfaces.md) | 行为组合、接收者和接口动态分派 |
| [泛型](Generics.md) | 类型参数、约束和 `comparable` |
| [移位操作](ShiftOperations.md) | 移位规则、大整数和模运算 |

## 实践原则

- 运行 `gofmt` 和 `go vet`。
- 并发代码使用 `go test -race ./...` 检测数据竞争。
- 每个 Goroutine 都要有明确退出路径。
- 接口优先保持小而聚焦，由调用方定义需求。
