## 特性
* firefly是一个追求高性能的一站式应用程序框架(含IOC、MVC框架，模板引擎，应用服务器，常用工具类)，性能大幅超越主流的(spring3、struts2) + tomcat架构
* 零依赖，仅仅依赖于jdk
* 精简、轻量、无侵入
* 使用简单，基于约定优于配置的思想，可完全使用Annotation方式 或 Annotation和XML混合方式 进行配置

## IOC
IOC为firefly的核心模块，支持Annotation或XML配置方式，组件生命周期为单例。

### xml声明组件
1. 把firefly.jar放入classpath下
2. 在classpath下创建firefly.xml文件
firefly.xml文件例子：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://code.google.com/p/firefly/beans"
                xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://code.google.com/p/firefly/beans 
http://firefly.googlecode.com/files/beans.xsd">

        <import resource="fruit.xml"/>
        <component-scan base-package="test.mixed"/>

        <bean id="foodRepository" class="test.mixed.impl.FoodRepositoryImpl">
                <property name="food">
                        <list>
                                <ref bean="apple"/>
                                <ref bean="orange"/>
                                <ref bean="strawberry"/>
                        </list>
                </property>
        </bean>

</beans>
```

firefly.xml配置说明：

1. `<import/>` 节点用来引入其他配置文件，可以声明多个引入多个配置xml文件
2. `<component-scan/>` 节点用来配置Annotation组件声明，表示annotation包扫描路径，可以配置多个component-scan节点，表示对多个包进行扫描。
3. `<bean/>` 节点把 test.mixed.impl.FoodRepositoryImpl? 声明成一个组件，id属性是可选的，不填写的时候只能按接口类型获取bean。
4. `<property/>` 节点通过name属性指定javabean中的set方法给组件进行依赖注入。
5. `<property/>` 节点下可选节点有`<value/><ref/><list/><array/><map/>`
 * `<value/>` 直接注入字面值，并且会根据其字面值自动判断类型，或者通过type属性声明value的类型
 * `<ref/>` 注入其他声明过的组件
 * `<list/>` 注入Collection接口的各种实现类，会自动匹配set方法参数类型，或者通过type指定特定类型的Collection实现类
 * `<array/>` 注入数组类型，会自动匹配set方法参数类型
 * `<map/>` 注入Map接口的各种实现类，可以通过type指定特定的map接口实现类，没有指定type时自动匹配set方法参数的类型
具体的xml配置参数可以参看 schema定义