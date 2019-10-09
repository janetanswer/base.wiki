# 1.HTTP基础知识
## 1.1.HTTP定义   
HyperText Transfer Protocol.超文本传输协议.  
HTTP 是一个用在计算机世界里的协议，它确立了一种计算机之间交流通信的规范，以及相关的各种控制和错误处理方式。

## 1.2.HTTP版本
### HTTP协议的进化目的：
+ 更复杂的信息：通过HTTP传输的不仅仅是简单的文字和图片，HTML页面有CSS，Javascript等
+ 更快的速度：通过长连接复用Socket连接节省TCP握手挥手时间；多个请求在一个连接上并行执行提高效率
+ 安全：信息安全

### HTTP协议特性
+ 1991 HTTP/0.9  
蒂姆·伯纳斯 - 李最初设想的系统里的文档都是只读的，所以只允许用“GET”动作从服务器上获取 HTML 文档，，并且在响应请求之后立即关闭连接，功能非常有限。但它充分验证了Web服务的可行性。

+ 1996 HTTP/1.0  
HTTP/1.0 并不是一个“标准”，只是记录已有实践和模式的一份参考文档，不具有实际的约束力，相当于一个“备忘录”。  
新特性包含：
  + 增加了HEAD、POST等新方法
  + 增加了相应状态码，标记可能的错误原因
  + 引入了 HTTP Header（头部）的概念，让 HTTP 处理请求和响应更加灵活；
  + 引入了协议版本号概念；
  + 传输的数据不再仅限于文本。

+ 1999 HTTP/1.1 RFC2616  
HTTP/1.1 是一个“正式的标准”。是当前使用最广泛的HTTP协议  
新特性包含：  
  + 增加了 PUT、DELETE 等新的方法；
  + 新增了24个错误状态响应码，能够更准确的处理反馈
  + 引入了更多的缓存控制策略例如Entity tag，If-Unmodified-Since, If-Match, If-None-Match等更多可供选择的缓存头来控制缓存策略。
  + 在请求头引入了range头域，允许响应数据分块（chunked），利于传输大文件；也可以
  + 强制要求 Host 头(请求消息中如果没有Host头域会报400 Bad Request错误)，可以解决一台物理服务器上存在多个虚拟主机，共享一个IP的问题。
  + 支持长连接(多个连接重复使用TCP连接，节省握手和挥手时间)和请求(Pipelining：后一个请求可以不用等前一个反馈)，提高了资源请求效率。

+ 2015 HTTP/2 RFC7540
Google在chrome上推出了SPDY协议，促使产生了HTTP/2。现在用的还不太广泛    
新特性包含：
  + 废弃了 1.1 里的请求流水线(Pipelining),采取了多路复用（multiplexing）,通过多个请求stream共享一个tcp连接的方式，解决了HOL blocking的问题，降低了延迟同时提高了带宽的利用率。
  + 请求优先级：多路复用带来一个新的问题是，在连接共享的基础之上有可能会导致关键请求被阻塞，支持优先级实现先加载什么内容。
  + header压缩：使用专用算法压缩头部，减少数据传输量。
  + 允许服务器主动向客户端推送数据
  + 基于HTTPS的加密协议传输，大大提高了传输数据的可靠性。


+ 2018 HTTP/3 
也是基于google的QUIC协议，还未正式发布。  


## 1.3.HTTP标准请求方法
目前 HTTP/1.1 规定了八种方法，单词都必须是大写的。
+ GET：获取资源，可以理解为读取或者下载数据。可以搭配头部字段实现对资源更精细的操作。  
  + 在URI后使用#可以获取页面后直接定位到某个标签所在的位置；  
  + 使用If-Modified-Since字段，仅当资源被修改时才会执行获取动作；  
  + 使用Range，只获取资源的一部分数据；  
+ HEAD：获取资源的头部信息，避免传输body数据的浪费。  
  + 比如要想检查一个文件是否存在，只要发个HEAD请求就可以了，没有必要把整个文件都取下来。  
  + 也可以用于检查文件是否有最新版本，服务器会在响应头里把文件的修改时间传回来。

+ POST：向资源提交数据，相当于写入或上传数据；相当于insert，不是幂等操作
+ PUT：类似 POST；相当于update，是幂等操作
+ DELETE：删除资源；
+ CONNECT：建立特殊的连接隧道；
+ OPTIONS：列出可对资源实行的方法；
+ TRACE：追踪请求 - 响应的传输路径。  
HTTP协议里没有限制只用这八种方法，可以任意添加请求方法，只要服务端和客户端都能理解就可以。比如LOCK方法可以锁定资源暂时不允许修改等。




# 2.HTTP报文格式
## 2.1 请求头部信息
### 2.1.1 Media Type 互联网媒体类型
Media Type，也叫做MIME类型。  
在Http协议消息头中，使用Content-Type来表示具体请求中的媒体类型信息。例如： Content-Type: text/html;charset:utf-8;  
  
常见的媒体格式类型如下：  
+ text/html  ：HTML格式
+ text/plain ：纯文本格式      
+ text/xml   ：XML格式
+ image/gif  ：gif图片格式    
+ image/jpeg ：jpg图片格式 
+ image/png  ：png图片格式  

以application开头的媒体格式类型:  
+ application/xhtml+xml ：XHTML格式
+ application/xml       ：XML数据格式
+ application/atom+xml  ：Atom XML聚合格式    
+ application/json      ：JSON数据格式
+ application/pdf       ：pdf格式  
+ application/msword    ：Word文档格式
+ application/octet-stream ：二进制流数据（如常见的文件下载）
+ application/x-www-form-urlencoded  ：<form encType=””>中默认的encType，form表单数据被编码为key/value格式发送到服务器（表单默认的提交数据的格式）

另外一种常见的媒体格式是上传文件之时使用的：  
+ multipart/form-data  ：需要在表单中进行文件上传时，就需要使用该格式














## 1.4. HTTP报文格式

### HTTP请求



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

HTTP组件库选型
在 Java 生态中，虽然有数不清的 HTTP client lib 组件库，但是大体可以分为这三类：
+ JDK 自带的 HttpURLConnection 标准库；  
使用 HttpURLConnection 发起 HTTP 请求最大的优点是不需要引入额外的依赖，但是使用起来非常繁琐，也缺乏连接池管理、域名机械控制等特性支持。在 Java 9 中，官方在标准库中引入了一个 high level、支持 HTTP/2 的 HttpClient. 
+ Apache HttpComponents HttpClient, 以及基于该库的 wrapper, 如 Unirest.  
Apache HttpComponents HttpClient 是最佳的 HTTP Client library 选择。但这个库当前还不支持 HTTP/2，支持 HTTP/2 的版本还处于 beta 阶段（2018.09.23），因此并不适合用于 Android APP 中使用。
+ 非基于 Apache HttpComponents HttpClient， 大量重写应用层代码的 HTTP client 组件库，典型代表是 OkHttp.  
由于当前 Apache HttpComponents HttpClient 版本并不支持 HTTP/2, 而 HTTP/2 对于移动客户端而言，无论是从握手延迟、响应延迟，还是资源开销看都有相当吸引力。因此这就给了高层次封装且支持 HTTP/2 的 http client lib 足够的生存空间。其中最典型的要数OkHttp.


## HTTP连接
- 我们把HTTP和TCP放在一起说。一次完整的HTTP通信包括建立TCP3次握手建立连接、HTTP一来一回4次通信、4次挥手断开连接。
![HTTP连接]()  
![HTTP连接2]()  
![HTTP连接3]()  

### 长连接和短连接  
- HTTP协议最早是无连接的，每次发送请求前要先于服务器建立连接、收到响应报文后立即关闭连接，这种称为“短连接”。    
- 在HTTP/1.1里改成默认启动keepalive长连接机制，不需要用什么特殊的头字段指定（也可以在头里指定用长连接机制： “Connection: keep-alive”），只要向服务器发送了第一次请求，后续的请求都会重复利用第一次打开的TCP连接，也就是长连接，在这个连接上收发数据。但是一直不关闭连接也有问题，如果有大量的空闲长连接只连不发，就会很快耗尽服务器资源。
- 利用HTTP长连接特性对服务器发起大量请求，导致服务器最终耗尽资源，停止服务，就是常说的DDos。


```diff
- 在浏览器里点击页面链接后发生了哪些事情？
+ DNS解析、失败进入错误页面、成功先从CDN获取缓存，没有缓存或者失效，回源到服务器，路由到Nginx接入层，有缓存直接返回，没缓存由web服务器交给应用服务器处理，结果原路返回，CDN加入缓存。
```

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

-- 连接池层可以通过启动job程序IdleConnectionsEvictor来回收过期socket，过期时间配置maxIdleTime来决定。


## HTTP认证方式

HTTP认证是基于质询/回应(challenge/response)的认证模式。一般来说，不建议一开始就将用户名和密码带着去访问服务器，因为可能会导致严重的安全问题，比如将用户凭据以明文形式发送给未认证的第三方。  


### Realm
Realm域提供了一种用户密码与web应用的映射关系。  
一个Web服务器中可以部署多个应用，服务于很多用户，但每个用户的权限可能是不一样的，所以出现了role这个概念。具有某个role，就可以访问该角色对应的应用，从而达到一种域的效果。
+ 每个用户可以设置不同的角色(在tomcat-users.xml中配置)
+ 每个应用中会设定可以访问的角色(在web.xml中配置)
+ 当tomcat启动后，就会通过Realm进行验证（在server.xml中配置），通过验证才可以访问该应用，从而达到角色安全管理的作用。


### BASIC认证
当一个客户端向HTTP服务器进行数据请求时，如果客户端未被认证，则HTTP服务器将通过基本认证过程对客户端的用户名及密码进行验证，以决定用户是否合法。客户端在接收到HTTP服务器的身份认证要求后，会提示用户输入用户名及密码，然后将用户名及密码以BASE64加密，加密后的密文将附加于请求信息中， 如当用户名为anjuta，密码为：123456时，客户端将用户名和密码用“：”合并，并将合并后的字符串用BASE64加密为密文，并于每次请求数据时，将密文附加于请求头（Request Header）中。HTTP服务器在每次收到请求包后，根据协议取得客户端附加的用户信息（BASE64加密的用户名和密码），解开请求包，对用户名及密码进行验证，如果用户名及密码正确，则根据客户端请求，返回客户端所需要的数据;否则，返回错误代码或重新要求客户端提供用户名及密码。  
  
BASIC基本认证步骤：  
+ 客户端访问一个受http基本认证保护的资源。
+ 服务器返回401状态，要求客户端提供用户名和密码进行认证。（验证失败的时候，响应头会加上WWW-Authenticate: Basic realm="请求域"。）
401 Unauthorized
WWW-Authenticate： Basic realm="WallyWorld"
+ 客户端将输入的用户名密码用Base64进行编码后，采用非加密的明文方式传送给服务器。
Authorization: Basic xxxxxxxxxx.
+ 服务器将Authorization头中的用户名密码解码并取出，进行验证，如果认证成功，则返回相应的资源。如果认证失败，则仍返回401状态，要求重新进行认证。  

Tips:  
+ Http是无状态的，同一个客户端对同一个realm内资源的每一个访问会被要求进行认证。
+ 客户端通常会缓存用户名和密码，并和authentication realm一起保存，所以，一般不需要你重新输入用户名和密码。
+ 以非加密的明文方式传输，虽然转换成了不易被人直接识别的字符串，但是无法防止用户名密码被恶意盗用。虽然用肉眼看不出来，但用程序很容易解密。

优点：  
+ 基本上所有流行的网页浏览器都支持Basic Authentication。  

缺点：
+ 虽然基本认证非常容易实现，但该方案建立在以下的假设的基础上，即：客户端和服务器主机之间的连接是安全可信的。特别是，如果没有使用SSL/TLS这样的传输层安全的协议，那么以明文传输的密钥和口令很容易被拦截。该方案也同样没有对服务器返回的信息提供保护。
+ 现存的浏览器保存认证信息直到标签页或浏览器被关闭，或者用户清除历史记录。HTTP没有为服务器提供一种方法指示客户端丢弃这些被缓存的密钥。这意味着服务器端在用户不关闭浏览器的情况下，并没有一种有效的方法来让用户登出。  

### Digest Authhentication(摘要认证)
Digest Authhentication可以看做是基本认证的增强版本，是HTTP1.1提出的基本认证的替代方法，不包含密码的明文传递。  
典型的认证过程包括如下步骤：  
+ 客户端请求一个需要认证的页面，但是不提供用户名和密码。通常这是由于用户简单的输入了一个地址或者在页面中点击了某个超链接。
+ 服务器返回401 "Unauthorized" 响应代码，并提供认证域(realm)，以及一个随机生成的、只使用一次的数值，称为密码随机数 nonce。
+ 此时，浏览器会向用户提示认证域(realm)（通常是所访问的计算机或系统的描述），并且提示用户名和密码。用户此时可以选择取消。
+ 一旦提供了用户名和密码，客户端会重新发送同样的请求，但是添加了一个认证头包括了响应代码。  

客户端请求 (无认证)：
```
    GET /dir/index.html HTTP/1.0
    Host: localhost
    (跟随一个新行，形式为一个回车再跟一个换行）
```
服务器响应：
```
    HTTP/1.0 401 Unauthorized
    Server: HTTPd/0.9
    Date: Sun, 10 Apr 2005 20:26:47 GMT
    WWW-Authenticate: Digest realm="testrealm@host.com",   //认证域
    qop="auth,auth-int",   //保护质量
    nonce="dcd98b7102dd2f0e8b11d0f600bfb0c093",  //服务器密码随机数
    opaque="5ccc069c403ebaf9f0171e9517f40e41"
    Content-Type: text/html
    Content-Length: 311
    
    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
     "http://www.w3.org/TR/1999/REC-html401-19991224/loose.dtd">
    <HTML>
      <HEAD>
    <TITLE>Error</TITLE>
    <META HTTP-EQUIV="Content-Type" CONTENT="text/html; charset=ISO-8859-1">
      </HEAD>
      <BODY><H1>401 Unauthorized.</H1></BODY>
    </HTML>
```
客户端请求 (用户名 "Mufasa", 密码 "Circle Of Life")：  
response 值由三步计算而成。当多个数值合并的时候，使用冒号作为分割符：  
1、对用户名、认证域(realm)以及密码的合并值计算 MD5 哈希值，结果称为 HA1。  
2、对HTTP方法以及URI的摘要的合并值计算 MD5 哈希值，例如，"GET" 和 "/dir/index.html"，结果称为 HA2。  
3、对HA1、服务器密码随机数(nonce)、请求计数(nc)、客户端密码随机数(cnonce)、保护质量(qop)以及 HA2 的合并值计算 MD5 哈希值。结果即为客户端提供的response 值。  
```
    GET /dir/index.html HTTP/1.0
    Host: localhost
    Authorization: Digest username="Mufasa",
     realm="testrealm@host.com",
     nonce="dcd98b7102dd2f0e8b11d0f600bfb0c093",
     uri="/dir/index.html",
     qop=auth,
     nc=00000001,//请求计数
     cnonce="0a4f113b",   //客户端密码随机数
     response="6629fae49393a05397450978507c4ef1",
     opaque="5ccc069c403ebaf9f0171e9517f40e41"
    (跟随一个新行，形式如前所述)。
```

服务器响应：
```
    HTTP/1.0 200 OK
    Server: HTTPd/0.9
    Date: Sun, 10 Apr 2005 20:27:03 GMT
    Content-Type: text/html
    Content-Length: 7984
    (随后是一个空行，然后是所请求受限制的HTML页面)
```  


## 队头阻塞
- Head-of-line blocking。队头阻塞”与短连接和长连接无关，而是由 HTTP 基本的“请求 - 应答”模型所导致的。因为 HTTP 规定报文必须是“一发一收”，这就形成了一个先进先出的“串行”队列。队列里的请求没有轻重缓急的优先级，只有入队的先后顺序，排在最前面的请求被最优先处理。如果队首的请求因为处理的太慢耽误了时间，那么队列里后面的所有请求也不得不跟着一起等待，结果就是其他的请求承担了不应有的时间成本。HTTP 协议建议客户端使用并发，避免这个问题，现在普遍的并发上限提高到了6~8，再不行就进行“域名分片”。



 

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

- GRPC

- Web Service  
Web Service 是一种由 W3C 定义的应用服务开发规范，使用 client-server 主从架构，通常使用 WSDL 定义服务接口，使用 HTTP 协议传输 XML 或 SOAP 消息，也就是说，它是一个基于 Web（HTTP）的服务架构技术，既可以运行在内网，也可以在适当保护后运行在外网。  






