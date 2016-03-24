### 特性列表

特性|描述|状态
---|---|---
Soa自定义报文|-|Done
Soa报文序列化与反序列化|-|Done
Socket通讯客户端与服务器端|-|DONE|
Netty通讯客户端与服务器端|-|DONE|
Netty通讯客户端支持长连接，同一实例的服务共享链接|-|DONE|
Netty通讯客户端连接使用连接池|-|TODO|
结合Zookeeper，服务端注册服务实例信息，客户端获取和更新服务实例信息|-|DONE|
Spring容器下自定义标签，配置标签，获取服务接口信息和注册|-|DONE|
客户端调用服务器端进行负载均衡（Random、LeastActive）|-|DONE|
客户端调用服务器端进行负载均衡（RoundRobin）|-|DONE|
客户端调用服务器端进行负载均衡（ConsistentHash）|-|TODO|
客户端记录通讯日志|-|DONE|
服务器端支持处理线程池|-|DONE|
服务器端记录请求包和返回包信息|-|DONE|
本地开发模块|-|DONE|
服务器端记录服务请求时间|-|DONE|
服务器端记录慢服务|-|DONE|
对一个请求的链的追踪|-|TODO|
服务追踪，提供与ZipKin或类似产品的集成能力|-|TODO|
在请求头中加入调试标志，提升DEBUG级别，可以查看服务的详细日志、SQL操作|-|TODO|
服务路由|-|TODO|
服务部署方式|-|TODO|
服务监控|-|DONE|
客户端代码生成（java）|-|DONE|
为每个服务提供自省的方法  getServiceMetadata，方便客户端工具|-|DONE|
提供命令行工具，可以以XML/JSON调用服务。（类似于WEB服务调用界面的CLI版本）|-|TODO|
服务器端提供对线程模型、线程池的配置能力。（可以通过后续的配置中心、环境变量等配置）|-|TODO|
服务日志，与分布式日志的集成|-|TODO|
服务配置能力设计（可以列一个专题）|-|TODO|
异步服务调用设计|-|TODO|
通讯报文中非必填的使用Option|-|DONE|
开发模式下启动jetty容器支持文档查看、模拟测试|-|DONE|
soa-core不依赖netty等开发包|-|DONE|
头信息会话信息Context，在服务当前线程中有效|-|DONE|
客户端连接超过空闲时间进行关闭释放|-|DONE|
客户端过滤链使用配置的方式|-|DONE| 
Failover机制|-|TODO|
    
    
    
    
    
    



