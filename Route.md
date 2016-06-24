#### 服务路由进度和使用说明

##### 配置

```
ip match ip'192.168.3.39' => ~ip'192.168.3.39'
//表示callerIp为192.168.3.39的请求不能访问192.168.3.39这台服务器
operatorId match n'10' => ip'192.168.3.39'
//表示operatorId为10的请求，只能访问192.168.3.39这台服务器
operatorId match n'12' => ~ip'192.168.3.39'
//表示operatorId为12的请求，不能访问192.168.3.39这台服务器
callerFrom match s'app' => ip'192.168.3.39'
//表示callerFrom为app的请求，只能访问192.168.3.39这台服务器
```

##### 过程

1. 启动容器
2. 通过工具类（已实现）向zookeeper写入路由配置
3. 构造客户端请求服务器 

##### 分析
1. ###### 请求
    ```
    HelloServiceClient client = new HelloServiceClient();
    try {
        System.out.println(client.sayHello("tom"));
    } ...
    ```
    ###### 结果
    ```
    10:04:50.197 [main] INFO  c.i.d.r.filter.LoadBalanceFilter - 路由过滤前可用列表[192.168.3.39]
    10:04:50.198 [main] INFO  c.i.d.r.filter.LoadBalanceFilter - 路由过滤后可用列表[]
    10:04:50.199 [main] INFO  c.i.d.r.filter.NetworkTimesFilter - com.isuwang.dapeng.hello.service.HelloService 1.0.0 sayHello 耗时:7ms
    Err-Core-098:无可用的服务实例
	at com.isuwang.dapeng.remoting.netty.SoaConnectionPoolImpl.getConnection(SoaConnectionPoolImpl.java:32)
	...
    ```
    ###### 分析
    此时，soaHeader中只有callerIp信息，callerIp为本地ip 192.168.3.39,根据规则，不能访问ip为192.168.3.39这台服务器，所以路由过滤后可用服务器列表为空，找不到可用服务。
    
2. ###### 请求
    ```
    InvocationContext context = InvocationContext.Factory.getCurrentInstance();
    SoaHeader header = new SoaHeader();
    header.setOperatorId(Optional.of(10));
    context.setHeader(header);
    System.out.println(client.sayHello("tom"));
    ```
    
    ###### 结果
    ```
    10:10:25.524 [main] INFO  c.i.d.r.filter.LoadBalanceFilter - 路由过滤前可用列表[192.168.3.39]
    10:10:25.524 [main] INFO  c.i.d.r.filter.LoadBalanceFilter - 路由过滤后可用列表[192.168.3.39]
    10:10:25.739 [main] INFO  c.i.d.r.filter.NetworkTimesFilter - com.isuwang.dapeng.hello.service.HelloService       1.0.0 sayHello 耗时:220ms
    hello, tom
    ```
    ###### 分析
    operatorId为10，可以访问192.168.3.39
    
3. ###### 请求
    ```
    InvocationContext context = InvocationContext.Factory.getCurrentInstance();
    SoaHeader header = new SoaHeader();
    header.setOperatorId(Optional.of(12));
    context.setHeader(header);
    System.out.println(client.sayHello("tom"));
    ```
    
    ###### 结果
    ```
    10:12:20.394 [main] INFO  c.i.d.r.filter.LoadBalanceFilter - 路由过滤前可用列表[192.168.3.39]
    10:12:20.394 [main] INFO  c.i.d.r.filter.LoadBalanceFilter - 路由过滤后可用列表[]
    10:12:20.395 [main] INFO  c.i.d.r.filter.NetworkTimesFilter - com.isuwang.dapeng.hello.service.HelloService 1.0.0 sayHello 耗时:6ms
    Err-Core-098:无可用的服务实例
	at com.isuwang.dapeng.remoting.netty.SoaConnectionPoolImpl.getConnection(SoaConnectionPoolImpl.java:32)
    ```
    ###### 分析
    operatorId为12，不能访问192.168.3.39
    
4. ###### 请求
    ```
    InvocationContext context = InvocationContext.Factory.getCurrentInstance();
    SoaHeader header = new SoaHeader();
    header.setOperatorId(Optional.of(12));
    header.setCallerFrom(Optional.of("app"));
    context.setHeader(header);
    System.out.println(client.sayHello("tom"));
    ```
    
    ###### 结果
    ```
    10:13:18.665 [main] INFO  c.i.d.r.filter.LoadBalanceFilter - 路由过滤前可用列表[192.168.3.39]
    10:13:18.666 [main] INFO  c.i.d.r.filter.LoadBalanceFilter - 路由过滤后可用列表[192.168.3.39]
    10:13:18.881 [main] INFO  c.i.d.r.filter.NetworkTimesFilter - com.isuwang.dapeng.hello.service.HelloService 1.0.0 sayHello 耗时:221ms
    hello, tom
    ```
    ###### 分析
    虽然operatorId为12，但是因为callerFrom为app,按照规则，可以访问192.168.3.39，所以请求成功了。
    > 这里有个规则冲突问题，operatorId和callerFrom的规则，对同一个请求都匹配成功了，但是结果是冲突的。目前是没有区分优先级，按照规则顺序，在后面的最终生效。
    

##### 待优化
1. NumPattern支持多个数字（List）        [Doing]
2. StringPattern支持多个字符串（List）  [Doing]
3. IpPattern支持多个Ip                  [ToDo]
4. 考虑添加优先级设置
5. 考虑IpPattern支持到端口