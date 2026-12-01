# 后台任务

<!-- id: architecture-background-jobs | tags: architecture, async, jobs -->

[English](background-jobs.en.md) · [返回目录](README.md)

## 适用场景

工作可能超过客户端可等待的时间，或需要在请求断开后继续执行。例如导入大文件、生成报表或转码。

## 方案与取舍

- 接口接收请求并持久化任务，返回任务 ID。后台工作进程领取任务、执行工作并记录结果。客户端用任务 ID 查询等待中、运行中、成功或失败的状态。
- 先保证已接受的任务能被领取。若任务存储与队列分开，设计记录和投递之间的恢复路径。为可重试的工作定义幂等键，避免同一逻辑任务重复执行时重复写入。
- 后台处理适合需要进度、恢复或重试的工作，也带来任务状态、调度和清理成本。工作很短且调用方需要即时结果时，同步处理通常更简单。

参考 [Microsoft 异步请求响应模式](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply)。
