#####ThreadLocal
- 无论是客户端的InvocationContext，还是服务端的TransactionContext，在当前线程中有效都是通过ThreadLocal来实现的。

dapeng框架的实现可以用下图大致描述：

![](http://o9iu29nwx.bkt.clouddn.com/context.png)

- 在客户端发起请求时，假如我们需要为每一个到来的请求创建一个上下文环境（比如：头信息SoaHeader、客户端请求唯一标识seqid、客户端的ip、port等等），然后这个上下文贯穿了这一次请求，任何处理操作都可以拿到这个上下文，最优的办法是利用ThreadLocal，将这些信息归于线程私有。相比于使用传统的方法ContextManager，ThreadLocal无需考虑线程安全的问题，而且高效、易用。
- 同理，服务端每处理一个请求，都创建一个TransactionContext，在处理请求的整个过程、服务监控等都可去拿这个上下文，直到返回结果给客户端，它的生命周期才结束。


######ThreadLocal
``` java 

public static TransactionContext getCurrentInstance() {
    // 首先从threadLocal拿到当前线程对应的上下文
    TransactionContext context = threadLocal.get();
    // 如果为null，就创建一个新的，并赋值到当前线程的ThreadLocalMap里面
    if (context == null) {
         context = getNewInstance();
         threadLocal.set(context);
    }

     return context;
 }

// ThreadLocal部分源码
public T get() {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        ThreadLocalMap.Entry e = map.getEntry(this);
        if (e != null) {
            @SuppressWarnings("unchecked")
            T result = (T)e.value;
            return result;
        }
    }
    return setInitialValue();
}

ThreadLocalMap getMap(Thread t) {
    return t.threadLocals;
}

// Thread 封装了一个ThreadLocalMap
public class Thread implements Runnable {
    ThreadLocal.ThreadLocalMap threadLocals = null;
}

```