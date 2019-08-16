# 1.HTTP基础知识
## HTTP定义   
HyperText Transfer Protocol. 超文本传输协议. HTTP 是一个用在计算机世界里的协议，它确立了一种计算机之间交流通信的规范，以及相关的各种控制和错误处理方式。

```diff
- 在浏览器里点击页面链接后发生了哪些事情？
+ DNS解析、失败进入错误页面、成功先从CDN获取缓存，没有缓存或者失效，回源到服务器，路由到Nginx接入层，有缓存直接返回，没缓存由web服务器交给应用服务器处理，结果原路返回，CDN加入缓存。
```

## HTTP连接
- 我们把HTTP和TCP放在一起说。一次完整的HTTP通信包括建立TCP3次握手建立连接、HTTP一来一回4次通信、4次挥手断开连接。
![HTTP连接]()  
![HTTP连接2]()  
![HTTP连接3]()  

### 长连接和短连接  
- HTTP协议最早是无连接的，每次发送请求前要先于服务器建立连接、收到响应报文后立即关闭连接，这种称为“短连接”。    
- 在HTTP/1.1里改成默认启动keepalive长连接机制，不需要用什么特殊的头字段指定（也可以在头里指定用长连接机制： “Connection: keep-alive”），只要向服务器发送了第一次请求，后续的请求都会重复利用第一次打开的TCP连接，也就是长连接，在这个连接上收发数据。但是一直不关闭连接也有问题，如果有大量的空闲长连接只连不发，就会很快耗尽服务器资源。
- 利用HTTP长连接特性对服务器发起大量请求，导致服务器最终耗尽资源，停止服务，就是常说的DDos。

### 长连接的超时控制
- 一个典型阻塞IO模型的主要缺点是网络socket仅当IO操作阻塞时才可以响应IO事件，所以当一个socket连接被放到connManager时，它可以保持活动状态但不能监控socket的状态和响应任何IO事件。所以如果服务端将这个连接关闭，客户端是不能知道连接状态的变化的。
- HTTP规范中没有详细说明一个长连接可能或者应该保持多长时间的连接。所以比较通用的做法是：
  - Step1: Client-->Server,请求中会带上Connnection:keep-alive表示我是支持长连接的。
  - Step2: Server-->Client,反馈中会告诉Client端是否关闭连接，如果保持连接应该保持多长时间
  1. Server端通过返回的Response头部中keep-alive(非标准协议)来告诉客户端应该保持多长时间的连接。
  2. 如果服务器端连接次数计数达到指定值时，则会在返回内容中添加Connection: close信息，表示该连接将被关闭。
  3. 如果Server端Keep-Alive不存在，Client端会假定无限期地保持连接。
- 如果服务端设置的超时时间小于客户端设置的超时时间，连接被server端close了，client端是不知道的。会发生如下报错：
  - 错误1：java.net.SocketException: Connection reset 
  - 错误2：java.net.SocketException: Broken pipe
  - 错误3：org.apache.http.NoHttpResponseException: *** failed to respond 
- 服务端超时控制：
  - 应用容器层，比如tomcat中keepAliveTimeout="60000"来控制连接的失效时间（如果没有设置keepAliveTimeout，取connectionTimeout="10000"的时间为keepalive的失效时间）。  
  - linux操作系统层（vi /etc/sysctl.conf）：配置net.ipv4.tcp_keepalive_time = 1200  net.ipv4.tcp_keepalive_probes = 5  net.ipv4.tcp_keepalive_intvl = 15这三个值来控制回收时间。 
- 客户端超时控制：
  - 通过和服务器端协商的getKeepAliveDuration时间来失效
  - 可以为特定的服务器指定keepAlive时间
  - 设置一个默认的keepAlive时间
```
private ConnectionKeepAliveStrategy myStrategy(ConnKeepAliveConfiguration connKeepAliveConfiguration) {
		ConnectionKeepAliveStrategy myStrategy = new ConnectionKeepAliveStrategy() {

		    public long getKeepAliveDuration(HttpResponse response, HttpContext context) {
		        // Honor 'keep-alive' header
		        HeaderElementIterator it = new BasicHeaderElementIterator(
		                response.headerIterator(HTTP.CONN_KEEP_ALIVE));
		        while (it.hasNext()) {
		            HeaderElement he = it.nextElement();
		            String param = he.getName();
		            String value = he.getValue();
		            if (value != null && param.equalsIgnoreCase("timeout")) {
		                try {
		                    return Long.parseLong(value) * 1000;
		                } catch(NumberFormatException ignore) {
		                }
		            }
		        }
		        
		        HttpHost target = (HttpHost) context.getAttribute(
		                HttpClientContext.HTTP_TARGET_HOST);
		        if (connKeepAliveConfiguration.getUrls().containsKey(target.getHostName())) {
		           return connKeepAliveConfiguration.getUrls().get(target.getHostName());
		        } else {
		            return connKeepAliveConfiguration.getDefaultKeepAliveSeconds();
		        }
		    }

		};
		
		return myStrategy;
	}
```
-- 连接池层可以通过启动job程序IdleConnectionsEvictor来回收过期socket，过期时间配置maxIdleTime来决定。
```
public static class IdleConnectionMonitorThread extends Thread {
  private final HttpClientConnectionManager connMgr;
  private volatile boolean shutdown;
  public IdleConnectionMonitorThread(HttpClientConnectionManager connMgr) {
    super();
    this.connMgr = connMgr;
  }
  @Override
  public void run() {
    try {
      while (!shutdown) {
        synchronized (this) {
        wait(5000);
        // Close expired connections
        connMgr.closeExpiredConnections();
        // Optionally, close connections
        // that have been idle longer than 30 sec
        connMgr.closeIdleConnections(30, TimeUnit.SECONDS);
      }
     }
    } catch (InterruptedException ex) {
     // terminate
    }
  }
  public void shutdown() {
    shutdown = true;
    synchronized (this) {
      notifyAll();
    }
  }
}

```







## 队头阻塞
- Head-of-line blocking。队头阻塞”与短连接和长连接无关，而是由 HTTP 基本的“请求 - 应答”模型所导致的。因为 HTTP 规定报文必须是“一发一收”，这就形成了一个先进先出的“串行”队列。队列里的请求没有轻重缓急的优先级，只有入队的先后顺序，排在最前面的请求被最优先处理。如果队首的请求因为处理的太慢耽误了时间，那么队列里后面的所有请求也不得不跟着一起等待，结果就是其他的请求承担了不应有的时间成本。HTTP 协议建议客户端使用并发，避免这个问题，现在普遍的并发上限提高到了6~8，再不行就进行“域名分片”。


## HTTP报文格式

- HTTP请求头部信息：  
    
![HTTP请求头部信息](https://github.com/janetanswer/base/blob/master/WikiImage/HTTP%E8%AF%B7%E6%B1%82%E5%A4%B4%E9%83%A8.png)

样例：  
GET /09-1 HTTP/1.1  
Host: www.chrono.com  
Content-Length: 17


Tips：  
Host字段是HTTP/1.1规范里要求必须出现的字段。 
Content-Length：标识报文的长度。   
在Nginx里，默认的请求头大小不能超过8K。  
常用的请求有GET、HEAD(只返回响应的头部信息)、POST(提交数据,类似insert)、PUT(修改已提交的数据，类似update)

 


- HTTP反馈头部信息：  
![HTTP反馈头部信息](https://github.com/janetanswer/base/blob/master/WikiImage/HTTP%E5%8F%8D%E9%A6%88%E5%A4%B4%E9%83%A8.png)

样例:  
HTTP/1.1 400 Bad Request  
Server: openresty/1.15.8.1  
Connection: close

Tips:  
RFC把状态码分为五类，有41个状态码  
1XX：表示还需要后续的操作  
2XX：成功。“200 OK” 成功；“204 NoContent” 成功，只有头部数据；“206 Partial Content” 断点续传。  
3XX：资源发生变动，需要客户端重新发送请求  
4XX：客户端错误，请求报文有误  
5XX：服务器错误。  

 

# 2.HTTP相关知识  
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

- CDN  
Content Delivery Network，内容分发网络。它应用了 HTTP 协议里的缓存和代理技术，代替源站响应客户端的请求。
CDN 也是现在互联网中的一项重要基础设施，除了基本的网络加加速外，还提供负载均衡、安全防护、边缘计算、跨运营商网络等功能，能够成倍地“放大”源站服务器的服务能力，很多云服务商都把 CDN 作为产品的一部分。  

- HTML  
HTML是 HTTP 协议传输的主要内容之一，它描述了超文本页面，用各种“标签”定义文字、图片等资源和排版布局，最终由浏览器“渲染”出可视化页面。广义上的 HTML 通常是指 HTML、JavaScript、CSS 等前端技术的组合，能够实现比传统静态页面更丰富的动态页面。



# 3.HTTP相关协议  
- HTTP相关协议  
![HTTP相关协议](https://github.com/janetanswer/base/blob/master/WikiImage/HTTP%E7%9B%B8%E5%85%B3%E5%8D%8F%E8%AE%AE.png)

- TCP/IP
第一层：链路层，MAC层。传输单位是帧(frame)
第二层：IP层。传输单位是包(packet)
第三层：TCP、UDP层。传输单位是段(segment)
第四层：应用层。传输单位是消息或者报文(message)

```diff
- DNS和CDN工作在哪一层？
+ 应用层
```

- DNS
Domain Name System

```diff
- DNS访问的顺序？
+ 浏览器dns缓存、操作系统缓存、本机hosts文件、dns服务器
```

- URL
Uniform Resource Identifier，统一资源标识符
![URL组成](https://github.com/janetanswer/base/blob/master/WikiImage/URL%E7%BB%84%E6%88%90.png)
Schema: 协议，表示资源应该使用哪种协议来访问，HTTP、FTP、FILE等  
分隔符://  
host:port：主机和端口  
path:资源路径，以“/”开始  
查询参数:以?开始，是多个“key=value”的字符串，用"&"连接  
样例：http://www.chrono.com:8080/11-1?uid=1234&name=mario&referer=xxx  
在URL里只能使用ASCII码，但如果要在URL里使用英语以外的其它语言，用%进行转译，例如空格会被转义成%20,中文用UTF-8编码后再转义，如“银河”会转义成“%E9%93%B6%E6%B2%B3”


- HTTPS  
HTTP over SSL/TLS，也就是运行在 SSL/TLS 协议上的 HTTP，HTTPS 相当于“HTTP+SSL/TLS+TCP/IP”
SSL 的全称是“Secure Socket Layer”
TLS，即“Transport Layer Security”

- 代理  
代理（Proxy）是 HTTP 协议中请求方和应答方中间的一个环节，作为“中转站”，既可以转发客户端的请求，也可以转发服务器的应答。  
代理有很多的种类，常见的有：
匿名代理：完全“隐匿”了被代理的机器，外界看到的只是代理服务器；
透明代理：顾名思义，它在传输过程中是“透明开放”的，外界既知道代理，也知道客户端；
正向代理：靠近客户端，代表客户端向服务器发送请求；
反向代理：靠近服务器端，代表服务器响应客户端的请求；
上一讲提到的 CDN，实际上就是一种代理，它代替源站服务器响应客户端的请求，通常扮演着透明代理和反向代理的角色。


- Web Service  
Web Service 是一种由 W3C 定义的应用服务开发规范，使用 client-server 主从架构，通常使用 WSDL 定义服务接口，使用 HTTP 协议传输 XML 或 SOAP 消息，也就是说，它是一个基于 Web（HTTP）的服务架构技术，既可以运行在内网，也可以在适当保护后运行在外网。  


