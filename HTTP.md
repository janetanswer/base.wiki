# HTTP基础知识
- HTTP   
HyperText Transfer Protocol. 超文本传输协议. HTTP 是一个用在计算机世界里的协议，它确立了一种计算机之间交流通信的规范，以及相关的各种控制和错误处理方式。





# HTTP相关知识  
- HTTP相关知识点  
![HTTP相关知识点](https://github.com/janetanswer/base/blob/master/WikiImage/HTTP%E7%9B%B8%E5%85%B3%E6%A6%82%E5%BF%B5.png)

- 浏览器(Web Browser)  
浏览器本质上是一个 HTTP 协议中的请求方，使用 HTTP 协议获取网络上的各种资源。当然，为了让我们更好地检索查看网页，它还集成了很多额外的功能。例如，HTML 排版引擎用来展示页面，JavaScript 引擎用来实现动态化效果，甚至还有开发者工具用来调试网页，以及五花八门的各种插件和扩展。  
在 HTTP 协议里，浏览器的角色被称为“User Agent”即“用户代理”

- Web服务器(Web Server)   
常用的Web Server有：Apache、Nginx、ISS、Jetty/Tomcat。 Web Server用于处理HTTP请求，可以产生一个静态页面或图片，进行页面跳转，或者把请求委托给服务器端(server-side)的一些其它程序处理(JSP脚本、servlets、ASP脚本、JavaScript、)，这些服务器端(server-side)的程序通常产生一个HTML的响应来让浏览器浏览。
 
- 应用服务器(Application Server)  
常用的应用服务器有：Jboss、Weblogic、WebSphere。  
应用服务器是通过各种协议(包括HTTP),把业务处理能力(应用程序接口API)暴露给客户端应用程序。


```diff
- Web服务器和应用服务器有什么区别？
+ Web服务器只是用于处理HTTP请求，将请求分发给后端服务，后端服务进行业务处理，最终返回结果给客户端。
+ Web服务器一般不访问数据库或者消息队列，也不进行复杂的业务计算等，最多查询一些静态页面或者图片。它的相关的策略配置用来实现负载平衡、缓存等。
+ 应用服务器暴露API给客户端服务器使用。
```

```diff
- Web服务器和应用服务器都有哪些? 通常怎么部署？
+ Web服务器主要是Apache、Nginx
+ Jboss：Jboss本来是个EJB容器，引入了Tomcat做为它的Web容器。Jboss和Web服务器在一个Java虚拟机中运行，Servlet调用EJB不通过网络，安全和性能都有优势。
+ Tomcat：是一个Web服务器，但也是一个Servlet容器，支持最新的Servlet和JSP规范，
+现在大部分应用服务器也包含Web服务器，这就意味着可以把Web服务器当做是应用服务器的一个子集，但实际生产上一般还是把Web服务器独立配置，和应用服务器一前一后，这种功能的分离有助于提高性能，降低对后台应用的影响。
```

```diff
- Web服务器有集群的概念吗？
- Web服务器后面是Servlet，Servlet再调用application server上的服务吗？
```

+ CDN  
Content Delivery Network，内容分发网络。它应用了 HTTP 协议里的缓存和代理技术，代替源站响应客户端的请求。
CDN 也是现在互联网中的一项重要基础设施，除了基本的网络加加速外，还提供负载均衡、安全防护、边缘计算、跨运营商网络等功能，能够成倍地“放大”源站服务器的服务能力，很多云服务商都把 CDN 作为产品的一部分。










- Web Service  
Web Service 是一种由 W3C 定义的应用服务开发规范，使用 client-server 主从架构，通常使用 WSDL 定义服务接口，使用 HTTP 协议传输 XML 或 SOAP 消息，也就是说，它是一个基于 Web（HTTP）的服务架构技术，既可以运行在内网，也可以在适当保护后运行在外网。  


- rpc  
就是把网络通信封装成了函数调用的形式，所以叫rpc。

soap是web service的消息格式。

RESTful是一种web服务接口的设计理念。

-