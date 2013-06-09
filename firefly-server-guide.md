## 特性

* 基于nio的高性能嵌入式应用服务器
* 使用简单，与firefly IOC、MVC框架无缝融合
* 轻量化，启动时间平均1秒左右

## Getting Started

```
firefly-system=INFO,/data/logs
firefly-access=INFO,/data/logs
```

* 在classpath下添加firefly-log.properties文件，firefly-access打印的是服务器访问日志。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://code.google.com/p/firefly/beans"
                xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://code.google.com/p/firefly/beans http://firefly.googlecode.com/files/beans.xsd">

        <component-scan base-package="com.firefly.benchmark"/>
        <mvc view-path="/template" view-encoding="UTF-8" />

        <!-- <bean class="com.firefly.server.http.Config">
		<property name="serverHome" value="/usr/app/myApp"></property>
		<property name="host" value="localhost"></property>
		<property name="port" value="7676"></property>
		<property name="keepAlive" value="false"></property>
	</bean> -->

</beans>
```

* 在classpath下添加firefly.xml文件，里面配置了模版引擎路径、字符集、以及annotation包扫描路径。
* 还可以通过添加com.firefly.server.http.Config的bean来配置HTTP Server，启动的时候调用ServerBootstrap.start("firefly.xml")启动服务器。

```java
@Controller
public class IndexController {
        @RequestMapping(value = "/index")
        public String index(HttpServletRequest request, HttpServletResponse response) {
                request.setAttribute("hello", "hello firefly");
                return "/index.html";
        }
}
```

* 添加controller，注册/index。

```java
public static void main(String[] args) throws Throwable {
        String serverHome = new File(new File(Bootstrap.class.getResource("/")
                                .toURI()).getParent(), "/page").getAbsolutePath();
        ServerBootstrap.start(serverHome, "localhost", 6655);
}
```

* 编写main函数，启动firefly应用服务器，serverHome是模版页面以及其他静态资源存放的根目录。
* 虽然controller注册的URI是/index，但是实际注册的URI应该是contextPath + servletPath + uri，firefly默认的contextPath为空字符串，servletPath是/app，所以实际访问地址是http://localhost:6655/app/index

## 参数详细说明

* firefly应用服务器绝大多数情况下只需要提供: serverHome, host, port 这三个参数运行即可，另外也提供了更详细的性能参数使用ServerBootstrap?.start(Config config)来启动。

<table>
<tr><th>参数</th><th>描述</th></tr>
<tr><td>configFileName</td><td>firefly MVC、IOC框架配置文件名，默认值为firefly.xml</td></tr>
<tr><td>encoding</td><td>字符编码，默认与firefly.xml中配置的字符编码一致</td></tr>
<tr><td>maxRequestLineLength</td><td>http request line 最大长度，默认8k</td></tr>
<tr><td>maxRequestHeadLength</td><td>http 请求头最大长度，默认16k</td></tr>
<tr><td>maxRangeNum</td><td>http multipart range 请求最大数量，默认为8</td></tr>
<tr><td>writeBufferSize</td><td>服务器write缓冲区大小，默认8k</td></tr>
<tr><td>maxSessionInactiveInterval</td><td>http session发呆时间，默认为10分钟</td></tr>
<tr><td>maxUploadLength</td><td>post请求最大长度，默认50MB</td></tr>
<tr><td>keepAlive</td><td>是否启用http长连接，默认true，最终服务器是否工作在长连接模式，还取决于Connection请求头以及http协议的版本</td></tr>
<tr><td>sessionIdName</td><td>sessionId的名称，默认jsessionid</td></tr>
<tr><td>httpSessionManager</td><td>http session管理器接口，默认为本地session管理</td></tr>
<tr><td>httpSessionAttributeListener</td><td>http session属性监听，当操作session属性时触发</td></tr>
<tr><td>httpSessionListener</td><td>http session监听，当session创建和销毁时触发</td></tr>
<tr><td>httpConnectionListener</td><td>http 连接监听，当建立和关闭http连接时触发</td></tr>
<tr><td>fileAccessFilter</td><td>静态文件访问过滤器，可以拦截服务器访问静态资源并做编程处理</td></tr>
<tr><td>pipeline</td><td>启用HTTP管线化请求，默认关闭</td></tr>
<tr><td>maxConnectionTimeout</td><td>连接超时，默认5秒</td></tr>
<tr><td>maxConnections</td><td>最大连接数限制，默认2000</td></tr>
<tr><td>errorPage</td><td>自定义错误页面</td></tr>
<tr><td>secure</td><td>启用TLS/SSL加密</td></tr>
<tr><td>credentialPath</td><td>服务端证书路径</td></tr>
<tr><td>keystorePassword</td><td>密钥仓库密码</td></tr>
<tr><td>keyPassword</td><td>密钥</td></tr>
</table>