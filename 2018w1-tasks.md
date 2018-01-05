# 本周任务
## 一.废弃项目的依赖(dapeng-remote-netty)
- [x] dapeng-transaction
- [x] tools 
- [x] dapeng-service-invoke
- [x] sbt新建项目,还会依赖dapeng-remoting-netty

## 二.代码review后提的修改点
- [x] Version1.3.0 -> 2.0.0-Snapshot
- [x] 新建dapeng-utils项目, 把dapeng-common项目以及 dapeng-core项目的util包转移到这个新项目
- [x] IPUtils从core中移除。移到 dapeng-utils中
- [x] 抽出Container中Bootstrap独立一个项目,且需更函数化风格
- [x] ClassLoaderManager去掉,依赖的classLoader调整为显式 注入
- [x] 类加载器重命名:
  ```
  sharedClassLoader -> CoreClassLoader,  
  platformClassLoader -> ContainerClassLoader, 
  appClassLoader -> ApplicationClassLoader
  ```
- [ ] TEnum 调整为 final id, final name 模式
- [x] HandlerFilterContext  rename to  FilterContextImpl
- [x] SoaPluginContainer 应该不需要. 可以去掉
- [x] core.socket.TSoaTransport去掉
- [ ] 为 Application接口补充文档。 返回List必须返回immutable
- [ ] ProcessorKey 调整为 immutable。
- [x] MetadataClient.getServiceMetadata 写死的IP要改
- [ ] SoaBaseCode改为SoaCode
- [x] Remove core.Context, 同时TransactionContext 不再继承 Context
- [x] SoaConnection 严重的错误设计。SoaConnection -> NettyClient -> Bootstrap 是1:1:1的，这是个严重的设计错,SoaConnection & NettyClient 考虑合并
- [x] SoaHeaderHelper不需要了,可以去掉
- [ ] SoaHeader的字段调整
  ```
   serviceName,
   methodName,
   versionName,
   callerFrom, (以前是对应Web,OSS, 是否还需要?)
   respCode,
   respMessage,
   callerIp,
   operatorId,  
   operatorName,
   customerId, -> (remove?)
   customerName, -> (remove?)
   transactionSequence,
   transactionId  -> (remove)
   callerTransactionId -> (new)
   calleeTransactionId -> (new)
   isAsyncCall   (remove)
   sessionId
  ```
- [ ] Version版本校验:参考core.Version中的实现。
- [ ] 客户端zookeeper逻辑优化
>zkAgent设置为一个无需管理状态, syncService(serviceName, ServiceZKInfo)
 需要保证将 ZK的信息同步到 ServiceZKInfo 中)
- [ ] 异步超时处理，同步超时处理可配置
- [x] filter.header 的写操作调整
>Filter. Header 是和 Client通讯的，write操作需要放到 Header Filter中，不在 dispatchFilter中处
- [x] dapeng-demo模块，目前只实现了java版的

## 三.目前的问题
- [ ] 老项目在新容器中需要做一些小改造. 需要有ISoaHeaderProxy的替换方案
- [x] 新容器standalone模式启动报错
- [ ] maven插件启动报错
- [X] 2.0服务端没处理异常,导致新容器在线测试的时候, 如果服务端处理请求的时候抛assert异常, 客户端反序列化的时候报错
- [X] 服务在调用其它服务的时候, 如果被调用服务没启动, 那么会抛空指针异常
  ```
  Exception in thread "pool-4-thread-1" java.lang.NullPointerException
        at com.isuwang.dapeng.registry.zookeeper.ZkClientAgentImpl.syncService(ZkClientAgentImpl.java:82)
        at com.isuwang.dapeng.client.netty.SoaConnectionPoolImpl.registerClientInfo(SoaConnectionPoolImpl.java:44)
        at com.xinzhi.services.parameter.ParameterServiceClient.<init>(ParameterServiceClient.java:31)
        at com.xinzhi.hospital.services.crm.sql.PatientSql$.parameterClient$lzycompute(PatientSql.scala:27)
  ```
- [ ] IPUtils目前在腾讯云中存在问题,在腾讯云中会报错:`wrong with get ip`.`腾讯云服务器的/etc/hosts没有配置hostname对应的真实ip`, 可先跳过

## 四.工具支持
sbt插件，maven插件，本地 三种模式下调通以下场景
### sbt
||java sync|java async|scala sync|scala async|
|----|----|----|----|----|
|java sync|Y|Y|Y|Y|
|java async|Y|Y|Y|Y|
|scala sync|Y|Y|Y|Y|
|scala async|Y|Y|Y|Y|

### maven
- [ ] javaClient -> javaServer
- [ ] javaClient -> scalaServer
- [ ] ScalaClient -> javaServer
- [ ] ScalaClient -> scalaServer
### standalone
- [x] javaClient -> javaServer
- [ ] javaClient -> scalaServer
- [ ] ScalaClient -> javaServer
- [x] ScalaClient -> scalaServer

# 后续任务
- [ ] 后续需review 客户端、服务端的代码，看看是否有哪些标准化的错误。统一规范为 err.core.001 形式。
- [ ] 日志优化
>是否要依赖 gson/Jackson-databind?是否需要将请求 志记录为JSON?
考虑把 日志Json化 放到 某个Filter中, 不直接在服务默认打印Json格式的日志 
- [ ] master选举,共用runtime节点,不需额外单独一个数据结构. 服务信息自带是否为master的属性

# 特性清单
- [ ] 高效的对象序列化反序列化
 - [ ] IDL支持多种数据类型....
- [ ] 提供java/scala/php的客户端代码生成功能
- [ ] 提供json调用功能(json<->thrift直接转换)
- [ ] 分布式事务支持
- [ ] 支持客户端/服务端同步/异步调用
- [ ] 支持多种负载均衡策略(random,runRobin,leastActive)
- [ ] 支持同步/异步调用超时
- [x] 提供maven以及sbt脚手架插件,开箱即用
- [ ] 提供详细的在线文档站点功能, 接口即文档, 无需额外编写接口文档
- [ ] 提供服务接口在线测试功能
- [ ] 提供基于命令行的工具套件
- [x] 支持定时任务服务
- [ ] 多节点服务的master选举


