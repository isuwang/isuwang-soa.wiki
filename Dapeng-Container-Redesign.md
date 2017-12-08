# Features
1. 更好的抽象 Container, Application, Service, Plugin 等模型，提供更好的结构性设计。
2. 更好的扩展机制。下面的特性主要通过扩展完成。
2. 异步服务重构。 HelloService + HelloServiceAsync + HelloServiceClient + HelloServiceAsyncClient
   - 当服务实现的是 HelloServiceAsync 接口时，服务端采用异步模型。
   - 当使用 HelloServiceAsyncClient时，客户端采用异步调用模型。
   - （ 服务端对同步、异步尽量使用统一的代码逻辑，避免重复）
3. 线程策略：方法可以在IO线程中执行，或者在线程池中执行（缺省）
4. 防服务雪崩。
5. 服务超时控制。可以设置服务（方法）是超时interruptable的，当服务超时，容器会自动interrupt处理，使其提前失败退出。
6. 限流支持
   - 可以设定某个服务、某个方法的最大并发数、最大排队数
   - 可以设定整个容器的最大并发数、最大排队数
   - 可以按caller IP设定最大的并发数、每秒最大请求数。
   - 可以按caller ID设定最大并发数、每秒最大请求数
   - （ 扩展检查，可以按 sourceIP 进行限流）
7. 优雅退出
8. 监控能力。
   - 每分钟统计信息：连接数、处理请求数、平均时长、成功率、最大处理时间等
   - 实时JMX信息：连接数、处理数、排队数， etc
9. 从maven库中加载服务的能力。（免本地部署）