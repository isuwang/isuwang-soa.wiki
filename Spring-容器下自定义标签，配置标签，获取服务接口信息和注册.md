## Spring 容器下自定义标签，配置标签，获取服务接口信息和注册

### 项目工程：isuwang-soa-spring

1. 编写service.xsd文件, xsd是schema的定义文件，配置的输入和解析输出都是以xsd为契约
   ```
    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <xsd:schema xmlns="http://soa-springtag.isuwang.com/schema/service"
                targetNamespace="http://soa-springtag.isuwang.com/schema/service"
                xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <xsd:element name="service" type="fieldType"/>
    <xsd:complexType name="fieldType">
        <xsd:attribute name="id" type="xsd:ID" use="optional"/>
        <xsd:attribute name="ref" type="xsd:string"/>
    </xsd:complexType>
    </xsd:schema>
    ```
    
2. 需要编写NamespaceHandler和BeanDefinitionParser完成解析工作，NamespaceHandler会根据schema和节点名找到某个BeanDefinitionParser，然后由BeanDefinitionParser完成具体的解析工作。因此需要分别完成NamespaceHandler和BeanDefinitionParser的实现类，Spring提供了默认实现类NamespaceHandlerSupport和AbstractSingleBeanDefinitionParser，简单的方式就是去继承这两个类：
    ```
    public class SoaServiceNamespaceHandler extends NamespaceHandlerSupport {
        @Override
        public void init() {
            registerBeanDefinitionParser("service", new SoaServiceBeanDefinitionParser());
        }
    }
    ```

    registerBeanDefinitionParser("service", new SoaServiceBeanDefinitionParser())用来把节点名和解析类联系起来，在配置中引用service配置项时，就会用SoaServiceBeanDefinitionParser 来解析配置，SoaServiceBeanDefinitionParser 就是本例中的解析类：
    ```
    public class SoaServiceBeanDefinitionParser implements BeanDefinitionParser {

    @Override
    public BeanDefinition parse(Element element, ParserContext parserContext) {
        String id = element.getAttribute("id");
        String ref = element.getAttribute("ref");

        if (StringUtils.isBlank(id))
            id = ref + "_SoaProcessor";

        BeanDefinitionBuilder builder = BeanDefinitionBuilder.genericBeanDefinition(SoaProcessorFactory.class);
        builder.addConstructorArgReference(ref);
        builder.addConstructorArgValue(ref);
        AbstractBeanDefinition beanDefinition = builder.getBeanDefinition();
        parserContext.getRegistry().registerBeanDefinition(id, beanDefinition);
        return beanDefinition;
        }
    }
    ```

    在解析过程同时将服务id注册到SoaProcessorFactory，由SoaProcessorFactory根据id产生服务实例，当通过定义的id获取bean的时候，获取的实际上是SoaProcessorFactory 接口中的getObject()方法返回的对象；以ref 为helloService作为例子，id则为helloService_SoaProcessor，SoaProcessorFactory会以此id创建soaBaseProcessor，实际上创建的是soaBaseProcessor的子类HelloServiceCodec$Processor
    ```
        public class SoaProcessorFactory implements FactoryBean<SoaBaseProcessor<?>> {
            private Object serviceRef;
            private String refId;
            public SoaProcessorFactory(Object serviceRef, String refId) {
                this.serviceRef = serviceRef;
                this.refId = refId;
          }

        @Override
        @SuppressWarnings("unchecked")
        public SoaBaseProcessor<?> getObject() throws Exception {
            final Class<?> aClass = serviceRef.getClass();
            final List<Class<?>> interfaces = Arrays.asList(aClass.getInterfaces());
            List<Class<?>> filterInterfaces = 
            interfaces.stream().filter(anInterface -> anInterface.isAnnotationPresent(Service.class)&&
                    anInterface.isAnnotationPresent(Processor.class))
                    .map(anInterface -> anInterface)
                    .collect(toList());

           if (filterInterfaces.isEmpty())    
                throw new RuntimeException("not config @Service & @Processor in " + refId);
            Class<?> interfaceClass = filterInterfaces.get(filterInterfaces.size() - 1);
            Processor processor = interfaceClass.getAnnotation(Processor.class);
            Class<?> processorClass = Class.forName(processor.className(), true, interfaceClass.getClassLoader());
            Constructor<?> constructor = processorClass.getConstructor(interfaceClass);
            SoaBaseProcessor soaBaseProcessor = (SoaBaseProcessor) constructor.newInstance(serviceRef);
            soaBaseProcessor.setInterfaceClass(interfaceClass);
            return soaBaseProcessor;
        }

        @Override
        public Class<?> getObjectType() {
            return SoaBaseProcessor.class;
        }

        @Override
        public boolean isSingleton() {
            return true;
        }
    }
    ```
    
3. 编写spring.handlers和spring.schemas关联所有部件 
为了把前面做的工作纳入体系中，spring提供了spring.handlers和spring.schemas这两个配置文件来完成这项工作。这两个文件需要自行编写并放入META-INF文件夹中，而且地址必须是META-INF/spring.handlers和META-INF/spring.schemas，spring会默认去载入它们，详细配置如下：

    META-INF/spring.handlers
    ```
    http\://soa-springtag.isuwang.com/schema/service=com.isuwang.soa.spring.SoaServiceNamespaceHandler
    ```    
    INF/spring.schemas
    ```
    http\://soa-springtag.isuwang.com/schema/service/service.xsd=META-INF/service.xsd
    ```   

    当使用到名为"http\://soa-springtag.isuwang.com/schema/service"的schema引用时，会通过com.isuwang.soa.spring.SoaServiceNamespaceHandler来完成解析

4. 在服务实例中的services.xml文件中引用service标签
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xmlns:soa="http://soa-springtag.isuwang.com/schema/service"
           xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd
           http://soa-springtag.isuwang.com/schema/service
           http://soa-springtag.isuwang.com/schema/service/service.xsd">
    
    <bean id="helloService" class="com.isuwang.soa.hello.HelloServiceImpl"/>
    <soa:service ref="helloService"/>
    </beans>
    ```
    
5. 载入bean、获取服务接口信息
    
    获取服务接口信息，通过实现FactoryBean的工厂类接口的SoaProcessorFactory的getObject()方法获取

    ```
    public SoaBaseProcessor<?> getObject() throws Exception {
        final Class<?> aClass = serviceRef.getClass();
        final List<Class<?>> interfaces = Arrays.asList(aClass.getInterfaces());

        List<Class<?>> filterInterfaces = interfaces.stream()
          .filter(anInterface -> anInterface.isAnnotationPresent(Service.class) && anInterface.isAnnotationPresent(Processor.class))
          .map(anInterface -> anInterface)
          .collect(toList());

        if (filterInterfaces.isEmpty())
            throw new RuntimeException("not config @Service & @Processor in " + refId);

        Class<?> interfaceClass = filterInterfaces.get(filterInterfaces.size() - 1);
        Processor processor = interfaceClass.getAnnotation(Processor.class);
        Class<?> processorClass = Class.forName(processor.className(), true, interfaceClass.getClassLoader());
        Constructor<?> constructor = processorClass.getConstructor(interfaceClass);
        SoaBaseProcessor soaBaseProcessor = (SoaBaseProcessor) constructor.newInstance(serviceRef);
        soaBaseProcessor.setInterfaceClass(interfaceClass);
        return soaBaseProcessor;
    }
    ```








