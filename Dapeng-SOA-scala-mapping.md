# Dapeng SOA scala mapping
#soa  
dapeng 作为一个 SOA 框架，其主要面对的是Java服务开发，而目前我们主要使用scala来进行服务开发，这样，在 IDL生成的 scetech/stub 代码与 scala代码进行适配时，存在一定的不友好性：
* struct 类型使用 Java PO，充斥着大量的构造、get、set调用。而scala是case class友好的语言，immutable也是我们更为提倡的编程模式。
```scala
  val request1 = new QueryCompanySubscribeDetailRequest()
  val condition = new QuerySubscribePurchaseCompanyCondition()
  condition.companyId = Optional.of(companyId)
  request1.setCondition(condition)
  val pageRequest = new TPageRequest
  pageRequest.limit = Integer.MAX_VALUE
  pageRequest.start = 0
  request1.setPageRequest(Optional.of(pageRequest))

  val companySubscribeDetails: util.List[TCompanySubscribeDetail] = purchaseCompanyServiceClient.queryCompanySubscribeDetails(request1).companySubscribeDetails()

```
More Scala Style:
```scala
val companySubscribeDetails: List[TCompanySubscribeDetail] = 
	purchaseCompanyServiceClient.queryCompanySubscribeDetails( 
		QueryCompanySubscribeDetailRequest( 
			condition = QuerySubscribePurchaseCompanyCondition( companyId = Some(companyId) ),
			pageRequest = PageRequest( start = 0, limit = MAX_VALUE)
		)
	)
```
* 数据类型映射，避免使用 `java.util.Optiontal`，而采用 `scala.Option`, 使用 `scala.BigDecimal`等。
* 容器类型映射。 使用scala.List, scala.Map, scala.Set 而非 java.util.Collection等。这可以让服务代码更加简洁。
* 为服务生成同步调用的客户端 + 移步调用的客户端。
```scala
trait HelloService {
	def sayHello(message: String): String
}

trait Async { }
trait HelloServiceAsync extends Async {
	def sayHello(message: String): Future[String]
}

object HelloServiceClient extends HelloService { ... }
object HelloServiceAsyncClient extends HelloServiceAsync { ... }
``` 
* 支持服务实现采用异步方式。
```scala
class HelloServiceImpl extends HelloServiceAsync {
}
```
采用异步方式实现的服务，同样可以通过 ```<soa service ref=“ref”/>```的方式生效。
