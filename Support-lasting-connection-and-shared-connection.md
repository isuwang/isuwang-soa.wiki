#####概要
- **SoaConnectionPool连接池** - 通过连接池获取连接，已创建的连接以key为"IP:Port"、value为“SoaConnection”保存到Map<String,SoaConnection>里面，每次获取连接的时候首先从Map里查，有则返回，无则创建一个新的连接，因此对于同一个服务实例，都共享同一个链接。
- **IdleConnectionManager空闲连接管理器** -启动一个线程定时检查（每10秒检查一次）Channel是否空闲，对于连续十次空闲的连接，销毁并释放资源。
- **通过SoaIdleHandler实现长连接** - 客户端与服务端在指定时间内没有任何读写请求，就会认为连接是idle的；在SoaIdleHandler中，通过截获IdleStateEvent事件，对读写空闲事件进行相应的操作（比如：ping）。




--------


1.SoaConnectionPoolImpl-连接池
``` java
public synchronized SoaConnection getConnection() throws SoaException {
   InvocationContext context = InvocationContext.Factory.getCurrentInstance();
   if (context.getCalleeIp() == null || context.getCalleePort() <= 0)
       throw new SoaException(SoaBaseCode.NotFoundServer);
       
   String connectKey = context.getCalleeIp() + ":" + String.valueOf(context.getCalleePort());
   if (connectionMap.containsKey(connectKey)) {
       return connectionMap.get(connectKey);
   }

   SoaConnectionImpl soaConnection = new SoaConnectionImpl(context.getCalleeIp(), context.getCalleePort());

   connectionMap.put(connectKey, soaConnection);

   return soaConnection;
}

```
>简单来说，在每一次Client发起连接的时候，从连接池获取连接，举例来说，如果客户端访问的还是192.168.0.1：8080服务器上的服务，那么返回的都是同一个Connection；否则，返回一个新的连接。


------

2.IdleConnectionManager 实现
``` java

 private static Map<Channel, AtomicInteger> channels = new ConcurrentHashMap<>();

 private static final long DEFAULT_SLEEP_TIME = 10000L;

 public static void addChannel(Channel channel) {

     if (!channels.containsKey(channel)) {
         AtomicInteger count = new AtomicInteger(1);
         channels.put(channel, count);
     } else {
         AtomicInteger count = channels.get(channel);
         count.incrementAndGet();
     }
 }

 public static void remove(Channel channel) {
     channels.remove(channel);
 }

 public void start() {
     live = true;

     final Thread targetThread = new Thread("Check idle connection Thread") {
         @Override
         public void run() {
             while (live) {
                 try {
                     checkIdleConnection();
                 } catch (Exception e) {
                     LOGGER.error("Check idle connection thread error", e);
                 }
             }
         }
     };
     targetThread.start();
 }

 protected void checkIdleConnection() throws InterruptedException {
     Set<Channel> keys = channels.keySet();
     // 拦截连续空闲10次的Channel，将其关闭并移除
     keys.stream().filter(channel -> channels.get(channel).get() > 10).forEach(channel -> {
         channel.close();
         remove(channel);

         LOGGER.info("channel closed because of too much idle time");
     });
     //sleep, check per 10 seconds default
     Thread.sleep(DEFAULT_SLEEP_TIME);
 }
```
>设置连接池SoaConnectionPool被创建的时候启动此空闲管理器；addChannel（）方法是在当连接一旦空闲就将其加入到channels中，并用count记录它的空闲次数；remove（）方法是在channel一旦被重用就将其从空闲channels集合移除，后续空闲也会再一次加入到channels中；对于连续空闲10次的channel，关闭并释放资源；


------

3.SoaIdleHandler 自定义空闲处理器
``` java
public class SoaIdleHandler extends ChannelHandlerAdapter {

  private static final Logger LOGGER = LoggerFactory.getLogger(SoaIdleHandler.class);

  @Override
  public void userEventTriggered(ChannelHandlerContext ctx, Object evt) throws Exception {

      if (evt instanceof IdleStateEvent) {
          IdleStateEvent e = (IdleStateEvent) evt;

          if (e.state() == IdleState.READER_IDLE) {
              ctx.close();
              LOGGER.info("读超时，关闭连接");

          } else if (e.state() == IdleState.WRITER_IDLE) {
              ctx.writeAndFlush(ctx.alloc().buffer(1).writeInt(0));

              if(LOGGER.isDebugEnabled())
                  LOGGER.debug("写超时，发送心跳包");

              //check times of write idle, close the channel if exceed specify times
              IdleConnectionManager.addChannel(ctx.channel());

          } else if (e.state() == IdleState.ALL_IDLE) {
              if(LOGGER.isDebugEnabled())
                  LOGGER.debug("读写都超时");
          }
      }

  }
}

// 客户端设置读超时时间15秒，写超时时间10秒
ch.pipeline().addLast(new IdleStateHandler(readerIdleTimeSeconds, writerIdleTimeSeconds, allIdleTimeSeconds), new SoaDecoder(), new SoaIdleHandler(), new SoaClientHandler(callBack));
     

// 服务端只设置读超时时间15秒
ch.pipeline().addLast(new IdleStateHandler(15, 0, 0), new SoaDecoder(), new SoaIdleHandler(), new SoaServerHandler(ProcessorCache.getProcessorMap()));

```
>简单来说，就是在空闲处理器中截获IdleStateEvent事件，在读空闲、写空闲、读写都空闲事件做处理，写超时发送心跳包，读超时关闭连接

