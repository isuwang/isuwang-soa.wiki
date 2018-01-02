## 未完成工作
## 一.废弃项目的依赖(dapeng-remote-netty)

- [ ] dapeng-transaction
- [ ] tools 
- [ ] dapeng-service-invoke

## 二.代码review后提的修改点

- [x] Version1.3.0 -> 2.0.0-Snapshot
- [x] 新建dapeng-utils项目, 把dapeng-common项目以及 dapeng-core项目的util包转移到这个新项目
- [x] IPUtils从core中移除。移到 dapeng-utils中
- [ ] 抽出netty中Bootstrap，合并SoaConnection & NettyClient
- [ ] 客户端zookeeper逻辑优化(zkAgent设置为一个无需管理状态, syncService(serviceName, ServiceZKInfo) 需要保证将 ZK的信息同步到 ServiceZKInfo 中)
- [ ] 异步超时处理，同步超时处理可配置
- [ ] dapeng-demo模块，目前只实现了java版的

## 三.目前的问题

- [x] Version1.3.0 -> 2.0.0-Snapshot
- [x] 新建dapeng-utils项目, 把dapeng-common项目以及 dapeng-core项目的util包转移到这个新项目
- [x] IPUtils从core中移除。移到 dapeng-utils中

## 四.工具支持
sbt插件，maven插件，本地 三种模式下调通以下场景
### sbt

- [ ] javaClient -> javaServer
- [ ] javaClient -> scalaServer
- [ ] ScalaClient -> javaServer
- [ ] ScalaClient -> scalaServer

### maven

- [ ] javaClient -> javaServer
- [ ] javaClient -> scalaServer
- [ ] ScalaClient -> javaServer
- [ ] ScalaClient -> scalaServer

### standalone
 
- [ ] javaClient -> javaServer
- [ ] javaClient -> scalaServer
- [ ] ScalaClient -> javaServer
- [ ] ScalaClient -> scalaServer



## 五.特性清单

- [ ] 提供java/scala/php的客户端代码生成功能
- [ ] 提供json调用功能(json<->thrift直接转换)
- [ ] 分布式事务支持
- [ ] 支持客户端/服务端同步/异步调用
- [ ] 支持多种负载均衡策略(random,runRobin,leastActive)
- [ ] 支持同步/异步调用超时
- [ ] 提供maven以及sbt插件,方便开发

