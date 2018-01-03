新的dapeng Json序列化框架,支持根据服务的请求响应元数据, 直接实现json String<-->ByteBuf的相互映射, 省去了通过三方Json解析包(例如Jackson,FastJson等)的传统模式下的中间环节:json String<-->java object<-->ByteBuf. 少了一道序列化反序列化操作, 没有中间商赚差价, 性能理论上当然是最优的.

dapeng Json的实际性能也让人期待. 底层的json解析器借鉴了[Spray-json](https://github.com/spray/spray-json)的基于字符流的方式.
然后通过定义一个CallBack接口对解析过程中的各种数据结构进行回调.
```
public interface JsonCallback {

    void onStartObject() throws TException;
    void onEndObject() throws TException;

    void onStartArray() throws TException;
    void onEndArray() throws TException;

    void onStartField(String name) throws TException;
    void onEndField() throws TException;

    void onBoolean(boolean value) throws TException;
    void onNumber(double value) throws TException;
    void onNull() throws TException;

    void onString(String value) throws TException;
}
```