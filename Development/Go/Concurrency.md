# Go 并发

Go 通过 Goroutine 提供轻量并发执行单元，通过 Channel 在 Goroutine 之间传递数据，也允许使用 `sync` 包保护共享状态。

## Goroutine

在函数调用前加 `go` 会在新的 Goroutine 中执行该函数：

```go
go func() {
    fmt.Println("running concurrently")
}()
```

Goroutine 共享同一地址空间，因此对共享内存的并发读写必须同步。主 Goroutine 退出时，程序不会等待其他 Goroutine 完成。

## Channel

Channel 是带类型的数据通路，`<-` 用于发送和接收：

```go
ch := make(chan int)

go func() {
    ch <- 42
}()

value := <-ch
```

无缓冲 Channel 的发送和接收通常需要双方就绪才能完成，因此可以用于同步。使用时必须确保不会永久阻塞。

## 有缓冲 Channel

第二个参数指定缓冲区容量：

```go
ch := make(chan int, 100)
```

缓冲区未满时发送不阻塞；缓冲区为空时接收阻塞。容量是限制而不是无限队列，仍需定义满载和消费停滞时的处理方式。

## range 与 close

```go
for value := range ch {
    fmt.Println(value)
}
```

只有发送者应关闭 Channel。向已关闭 Channel 发送会 panic，关闭已关闭 Channel 也会 panic。接收者可以通过第二个返回值判断是否关闭：

```go
value, ok := <-ch
if !ok {
    // Channel 已关闭且没有剩余数据
}
```

Channel 并非必须关闭。只有当接收者需要知道“不会再有新值”时才关闭，例如终止 `range`。

## Context 与取消

长任务应支持取消，避免 Goroutine 泄漏：

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

select {
case result := <-results:
    return result, nil
case <-ctx.Done():
    return nil, ctx.Err()
}
```

## 常见原则

- 优先通过 Channel 传递所有权，减少共享可变状态。
- 每个启动的 Goroutine 都应有明确退出路径。
- 使用 `errgroup`、`WaitGroup` 或 Channel 等待任务完成。
- 运行 `go test -race ./...` 检测数据竞争。
- 关闭 Channel 是发送方职责；不要把关闭当成广播取消的唯一方式。
