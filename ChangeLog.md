* 2016-7
  * 修复binary类型数据传输抛异常的bug
  * 服务竞选Master
  * 修复第一次连接失败后不会重连的bug
  * 服务路由支持serviceName, methodName
  * 添加指定callerIp的能力
  * 修复jsonArray解析出错问题

* 2016-8 
  * 全局事务管理器分主从
  * 修复服务路由监听后解析不清空原数据的bug
  * 可以从不同的zookeeper(主从)获取服务信息
  * kafka消息订阅
  * 修复服务内调用服务时，原始调用端信息丢失问题
  * 优化 1.不缓存所有服务信息，需要才获取并缓存 2.异步获取转为同步 3.根据zookeeper不同寻找不同的配置和路由
  * 优化服务路由，支持version
  * release 1.1.0版本
 