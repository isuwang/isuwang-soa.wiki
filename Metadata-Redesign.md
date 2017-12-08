dapeng是一个非常强烈的依赖metadata的框架，元信息在dapeng中无处不在。
受 [Avro](https://avro.apache.org/docs/current/spec.html) 的影响， 我们可以对dapeng的metadata进行增强，从而实现更为强大的功能支持。

# Features
1. 设计一个新的 Schema 模型，使用IDL来描述Schema(metadata)，并使用Thrift、JSON、XML等来交换metadata。
2. 所有的服务提供更强大的 Schema reflect 服务，客户端可以查询服务的元信息
   - full service metadata （目前支持）
   - method metadata
   - struct metadata
3. 设计一个新的外部Struct模型： StructWithSchema
   - Struct Metadata + Struct Data
   - Struct URI(qualifies name: service:version + qualified struct name)
4. Redis 工具支持：支持高效的存储 struct，以及良好的客户端工具。
   - 可以将 StructWithSchema 存储到redis （只存储 struct uri）
   - 同时将 struct metadata 作为独立的key 存储到 redis (也可以在丢失时，从服务中恢复)
   - 提供 API 将 Struct 序列化到 redis（自动处理struct metadata）
   - 提供 Lua procedure，可以直接返回 JSON 格式的 struct.
5. 基于新的元信息，提供更好的 JavaScript 动态绑定。可以直接在nodejs中使用服务。
6. （ 基于新的元信息，提供非常动态的 Scala 绑定。譬如：import $dapeng.`demo.HelloService:1.0.0` 无需在本地有任何的客户端代码，所有的代码可以实时动态生成。再结合 ammoniate 的REPL能力。）
