### 特性列表

特性|描述|状态|
---|---|---|
Soa自定义报文|-|DONE|
Soa报文序列化与反序列化|-|DONE|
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
