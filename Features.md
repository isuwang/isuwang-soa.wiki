### 特性列表
    Soa自定义报文
    Linked: 服务报文协议

    Soa报文序列化与反序列化

    public class SoaHeaderSerializer implements TBeanSerializer<SoaHeader> {
       public void read(T bean, TProtocol iprot) throws TException {
          //TODO
       }

       public void write(T bean, TProtocol oprot) throws TException {
       	  //TODO
       }

       public void validate(T bean) throws TException {
          //TODO
       }
    }


    Socket通讯客户端与服务器端
    Netty通讯客户端与服务器端

    Netty通讯客户端支持长连接，同一实例的服务共享链接

    1. 服务实例中的Host与Port作为唯一的参考值
    2. 相同的参考值使用同一连接，保持长连接，同时保持心态机制


    Netty通讯客户端连接使用连接池
    结合Zookeeper，服务端注册服务实例信息，客户端获取和更新服务实例信息

    Zookeeper下的异常处理

    1. Zookeeper Server集群（3台），断开其中某一台，服务器端与客户端不影响。
    2. 服务端与Zookeeper Server断开连接或失效，重新连接后自动重新注册服务实例信息。
    3. 客户端与Zookeeper Server断开连接或失效，重新连接或自动重新获取服务实例信息。


    Spring容器下自定义标签，配置标签，获取服务接口信息和注册

    <soa:service id="..." ref="..." />


    客户端调用服务器端进行负载均衡（Random、LeastActive）
    Linked：负载均衡
    客户端调用服务器端进行负载均衡（RoundRobin、 ConsistentHash）
    Linked：负载均衡

    客户端记录通讯日志

    1. 日志过滤器
    2. 记录请求包和返回包的JSON格式
    3. 可以通过系统参数配置是否记录日志


    服务器端支持处理线程池

    1. 通过系统参数配置是否启用线程池


    ZooKeeper，在开发模式下客户端可以直接通过环境变量制定服务地址。

    服务器端记录请求包和返回包信息

    1. 新增过滤器
    2. 记录请求包和返回包的JSON格式
    3. 可以通过系统参数配置是否记录日志


    服务器端记录服务请求时间

    1. 新增过滤器
    2. 记录服务的处理时间


    服务器端记录慢服务

    1. 新增过滤器
    2. 记录服务时间超过30秒的服务堆栈到日志


    对一个请求的链的追踪
    服务追踪，提供与ZipKin或类似产品的集成能力。
    在请求头中加入调试标志，提升DEBUG级别，可以查看服务的详细日志、SQL操作。 
    服务路由（先思考，较复杂）

    服务部署方式（高）

    容器部署目录
    |-- Soa Container                          Soa容器平台
    |   |-- bin                                Soa脚本
    |   |   |-- lib                            Soa容器jar包
    |   |   |   |-- isuwang-soa-container.jar  容器jar包
    |   |   |-- startup.sh                     启动脚本
    |   |   |-- shutdown.sh                    关闭脚本
    |   |   |-- version.sh                     版本脚本
    |   |   |-- isuwang-soa-engine.jar         引擎jar包
    |   |-- lib                                公共依赖jar包
    |   |   |-- isuwang-soa-core.jar           core jar包
    |   |   |-- ...
    |   |-- conf                               配置文件目录
    |   |   |-- containers.xml                 容器配置
    |   |   |-- logback.xml                    日志配置
    |   |-- apps                               服务目录
    |   |   |-- service-a/*.jar                服务a
    |   |   |-- service-b.jar                  服务b
    |   |   |-- service-c_d_f.jar              服务c,d,f
    |   |-- logs                               日志目录
    -------------------------------------------------------

    技术要点：
    1. 开发soa-maven-plugin的插件，支持在ide中启动服务
    2. 在容器启动时进行classloader加载
    3. 加载服务classloader时对服务jar里的spring进行加载
    4. apps下的jar都独立classloader


    服务监控

    静态参数配置

    1. 服务Metadata的配置
    2. 服务负载均衡与权重的配置
    3. 服务线程池策略的配置


    客户端代码生成

    1. Service metadata xml
    2. Java client          --> ok
    3. Js client
    4. Scala client


    为每个服务提供自省的方法  getServiceMetadata，方便客户端工具。
    提供命令行工具，可以以XML/JSON调用服务。（类似于WEB服务调用界面的CLI版本）
    服务器端提供对线程模型、线程池的配置能力。（可以通过后续的配置中心、环境变量等配置）
    服务日志，与分布式日志的集成。
    服务配置能力设计（可以列一个专题）
    异步服务调用设计（优先级较低，仅用于特定的需要超高性能的场景）
    通讯报文中非必填的使用Option
    开发模式下启动jetty容器支持文档查看、模拟测试
    soa-core不依赖netty等开发包
    头信息会话信息Context，在服务当前线程中有效
    客户端连接超过空闲时间进行关闭释放
    客户端过滤链使用配置的方式
    通过工具生成的实体对象，加入toString方法
    Failover机制




