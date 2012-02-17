* firefly是一个追求高性能的一站式应用程序框架(含IOC、MVC框架，模板引擎，应用服务器，常用工具类)，性能大幅超越主流的(spring3、struts2) + tomcat架构
* 零依赖，仅仅依赖于jdk
* 精简、轻量、无侵入
* 使用简单，基于约定优于配置的思想，可完全使用Annotation方式 或 Annotation和XML混合方式 进行配置

## IOC
IOC为firefly的核心模块，支持Annotation或XML配置方式，组件生命周期为单例。

#### xml声明组件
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