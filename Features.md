### 特性列表

特性|描述|状态|
---|---|---|
[Soa自定义报文](https://github.com/isuwang/isuwang-soa/wiki/protocol)|-|`DONE`|
Soa报文序列化与反序列化|-|`DONE`|
Socket通讯客户端与服务器端|-|`DONE`|
Netty通讯客户端与服务器端|-|`DONE`|
[Netty通讯客户端支持长连接，同一实例的服务共享链接](https://github.com/isuwang/isuwang-soa/wiki/Support-lasting-connection-and-shared-connection)|-|`DONE`|
Netty通讯客户端连接使用连接池|-|`TODO`|
[服务端注册服务实例信息，客户端获取和更新服务实例信息](https://github.com/isuwang/isuwang-soa/wiki/%E6%9C%8D%E5%8A%A1%E7%AB%AF%E6%B3%A8%E5%86%8C%E6%9C%8D%E5%8A%A1%E5%AE%9E%E4%BE%8B%E4%BF%A1%E6%81%AF%EF%BC%8C%E5%AE%A2%E6%88%B7%E7%AB%AF%E8%8E%B7%E5%8F%96%E5%92%8C%E6%9B%B4%E6%96%B0%E6%9C%8D%E5%8A%A1%E5%AE%9E%E4%BE%8B%E4%BF%A1%E6%81%AF)|-|`DONE`|
[Spring容器下自定义标签，配置标签，获取服务接口信息和注册](https://github.com/isuwang/isuwang-soa/wiki/Customized-Spring-label)|-|`DONE`|
客户端调用服务器端进行负载均衡（Random、LeastActive）|-|`DONE`|
客户端调用服务器端进行负载均衡（RoundRobin）|-|`DONE`|
客户端调用服务器端进行负载均衡（ConsistentHash）|-|`TODO`|
客户端记录通讯日志|-|`DONE`|
服务器端支持处理线程池|-|`DONE`|
服务器端记录请求包和返回包信息|-|`DONE`|
本地开发模块|-|`DONE`|
服务器端记录服务请求时间|-|`DONE`|
服务器端记录慢服务|-|`DONE`|
对一个请求的链的追踪|-|`TODO`|
服务追踪，提供与ZipKin或类似产品的集成能力|-|`TODO`|
请求头加调试标志，提升DEBUG级别，查看服务详细日志SQL操作|-|`TODO`|
[服务路由](https://github.com/isuwang/isuwang-soa/wiki/Route)|-|`DONE`|
服务部署方式|-|`TODO`|
服务监控|-|`DONE`|
客户端代码生成（java）|-|`DONE`|
为每个服务提供自省的方法  getServiceMetadata，方便客户端工具|-|`DONE`|
[提供命令行工具，可以以XML/JSON调用服务](https://github.com/isuwang/isuwang-soa/wiki/Dapeng-Command-Tools)|-|`DONE`|
服务器端提供对线程模型、线程池的配置能力。|-|`TODO`|
服务日志，与分布式日志的集成|-|`TODO`|
服务配置能力设计（可以列一个专题）|-|`TODO`|
[异步服务调用设计](https://github.com/isuwang/isuwang-soa/wiki/Asynchronous-call-design)|-|`DONE`|
通讯报文中非必填的使用Option|-|`DONE`|
开发模式下启动jetty容器支持文档查看、模拟测试|-|`DONE`|
soa-core不依赖netty等开发包|-|`DONE`|
[头信息会话信息Context，在服务当前线程中有效](https://github.com/isuwang/isuwang-soa/wiki/%E5%A4%B4%E4%BF%A1%E6%81%AF%E4%BC%9A%E8%AF%9D%E4%BF%A1%E6%81%AFContext%EF%BC%8C%E5%9C%A8%E6%9C%8D%E5%8A%A1%E5%BD%93%E5%89%8D%E7%BA%BF%E7%A8%8B%E4%B8%AD%E6%9C%89%E6%95%88)|-|`DONE`|
客户端连接超过空闲时间进行关闭释放|-|`DONE`|
客户端过滤链使用配置的方式|-|`DONE`| 
Failover机制|-|`DONE`|
服务方法并发限制|-|`TODO`|
分布式事务|-|`DONE`|
[服务竞选Master](https://github.com/isuwang/isuwang-soa/wiki/Run-for-Master-with-Zookeeper)|-|`DONE`|
[kafka消息订阅](kafka message subcribe)|-|`DONE`|
[定时任务](https://github.com/isuwang/isuwang-soa/wiki/Time-Scheduled-Task)|-|`DONE`|
[使用同一个线程调用本容器的其他服务，不经过网络传输](https://github.com/isuwang/isuwang-soa/wiki/Call-local-service-in-one-thread)|-|`DOING`|