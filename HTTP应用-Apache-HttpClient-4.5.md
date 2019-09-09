## 参考文档
[Apache HttpClient 4.5 官方教程](http://hc.apache.org/httpcomponents-client-4.5.x/)  
[HttpClient 4.5 中文教程](https://blog.csdn.net/u011179993/column/info/httpclient)  
[HTTP authenticationHTTP身份验证](https://www.cnblogs.com/loveyakamoz/archive/2011/07/21/2113247.html)

[高并发场景下的httpClient优化使用](https://www.cnblogs.com/bethunebtj/p/8493379.html)  
[Client的keepalive以高效利用长连接](https://dongliboyqq.iteye.com/blog/2409122)
[HTTP认证与https简介](https://www.cnblogs.com/xzwblog/p/6834663.html)


## HttpClient
+ HttpClient is expected to transmit the request to the target server return a corresponding response object, or throw an exception if execution was unsuccessful.    
HttpClient是用于将Http请求发给服务端并获取反馈结果。  

+ Generally HttpClient implementations act as a facade to a number of special purpose handler or strategy interface implementations responsible for handling of a particular aspect of the HTTP protocol such as redirect or authentication handling or making decision about connection persistence and keep alive duration. This enables the users to selectively replace default implementation of those aspects with custom, application specific ones.  
HttpClient实现作为特殊目的的处理器或策略接口的门面，负责处理HTTP协议特定的方面，比如重定向处理，认证处理，为连接持久化做决定或者保持持续连接。这使得用户使用自定义的、应用程序特定方面的实现来取代那些默认的实现。  
以下例子用于设置keepalive时间的设置：
```
ConnectionKeepAliveStrategy keepAliveStrat = new DefaultConnectionKeepAliveStrategy() {

    @Override
    public long getKeepAliveDuration(
            HttpResponse response,
            HttpContext context) {
        long keepAlive = super.getKeepAliveDuration(response, context);
        if (keepAlive == -1) {
            // Keep connections alive 5 seconds if a keep-alive value
            // has not be explicitly set by the server
            keepAlive = 5000;
        }
        return keepAlive;
    }

};
CloseableHttpClient httpclient = HttpClients.custom()
        .setKeepAliveStrategy(keepAliveStrat)
        .build();
```

+ HttpClient implementations are expected to be thread safe. It is recommended that the same instance of this class is reused for multiple request executions.  
HttpClient实现是线程安全的。对于不同的请求执行，这个类的相同实例是可复用的。

+ When an instance CloseableHttpClient is no longer needed and is about to go out of scope the connection manager associated with it must be shut down by calling the CloseableHttpClient#close() method.  
当一个HttpClient实例不再需要时并且它不在连接管理器之内时，必须通过CloseableHttpClient#close()方法关闭。



## HTTP request
+ HttpClient supports out of the box all HTTP methods defined in the HTTP/1.1 specification: GET, HEAD, POST, PUT, DELETE, TRACE and OPTIONS. There is a specific class for each method type.: HttpGet, HttpHead, HttpPost, HttpPut, HttpDelete, HttpTrace, and HttpOptions.  
HTTP 1.1中定义的操作类型(GET, HEAD, POST, PUT, DELETE, TRACE and OPTIONS)都提供了特定的类支持(HttpGet, HttpHead, HttpPost, HttpPut, HttpDelete, HttpTrace, and HttpOptions)  
```diff
HttpGet httpget = new HttpGet("http://www.google.com/search?hl=en&q=httpclient&btnG=Google+Search&aq=f&oq=");
```
+ HttpClient provides URIBuilder utility class to simplify creation and modification of request URIs.  
可以使用URIBuilder来定义一个URL
```diff
URI uri = new URIBuilder()
        .setScheme("http")
        .setHost("www.google.com")
        .setPath("/search")
        .setParameter("q", "httpclient")
        .setParameter("btnG", "Google Search")
        .setParameter("aq", "f")
        .setParameter("oq", "")
        .build();
HttpGet httpget = new HttpGet(uri);

//stdout>http://www.google.com/search?q=httpclient&btnG=Google+Search&aq=f&oq=
System.out.println(httpget.getURI());
```



## HTTP response
+ HTTP response is a message sent by the server back to the client after having received and interpreted a request message. 
```diff
HttpResponse response = new BasicHttpResponse(HttpVersion.HTTP_1_1, 
HttpStatus.SC_OK, "OK");

// stdout> HTTP/1.1
System.out.println(response.getProtocolVersion());
// stdout> 200
System.out.println(response.getStatusLine().getStatusCode());
// stdout> OK
System.out.println(response.getStatusLine().getReasonPhrase());

```

## HTTP entity
+ HTTP报文内容使用Entity Content   
The entity is created when executing a request with enclosed content or when the request was successful and the response body is used to send the result back to the client.To read the content from the entity, one can either retrieve the input stream via the HttpEntity#getContent() method, which returns an java.io.InputStream, or one can supply an output stream to the HttpEntity#writeTo(OutputStream) method, which will return once all content has been written to the given stream.

```diff
StringEntity myEntity = new StringEntity("important message", 
   ContentType.create("text/plain", "UTF-8"));

//Content-Type: text/plain; charset=utf-8
System.out.println(myEntity.getContentType());
//17
System.out.println(myEntity.getContentLength());
//important message
System.out.println(EntityUtils.toString(myEntity));
//17
System.out.println(EntityUtils.toByteArray(myEntity).length);
```
+ In order to ensure proper release of system resources one must close either the content stream associated with the entity or the response itself  
建议调用完成后，尽快关闭资源。InputStream的关闭和http response的关闭是有区别的：关闭InputStream是可以保持住底层的socket连接的，只是消费entity content，而http response的关闭是会立即关闭底层的socket连接。  

+ 使用EntityUtils来消费和关闭 Entity Content    
HttpClient also comes with the EntityUtils class, which exposes several static methods to more easily read the content or information from an entity. Instead of reading the java.io.InputStream directly, one can retrieve the whole content body in a string / byte array by using the methods from this class. However, the use of EntityUtils is strongly discouraged unless the response entities originate from a trusted HTTP server and are known to be of limited length.  
EntityUtils 提供了一些静态方法，可以更加容易地从实体中读取内容或信息。代替直接读取 java.io.InputStream，也可以使用这个类中的方法以字符串/字节数组的形式获取整个内容体。然而，在不能保证服务端是可信的且已知的长度限制的情况下，EntityUtils的使用是强烈不鼓励的
```
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpGet httpget = new HttpGet("http://localhost/");
CloseableHttpResponse response = httpclient.execute(httpget);
try {
    HttpEntity entity = response.getEntity();
    if (entity != null) {
        long len = entity.getContentLength();
        if (len != -1 && len < 2048) {
            System.out.println(EntityUtils.toString(entity));
        } else {
            // Stream content out
        }
    }
} finally {
    response.close();
}
```
+ 重复消费Entity Content  
In some situations it may be necessary to be able to read entity content more than once. In this case entity content must be buffered in some way, either in memory or on disk. The simplest way to accomplish that is by wrapping the original entity with the BufferedHttpEntity class. This will cause the content of the original entity to be read into a in-memory buffer. In all other ways the entity wrapper will be have the original one.  
如果内容需要反复读取，考虑使用BufferedHttpEntity 
```
CloseableHttpResponse response = <...>
HttpEntity entity = response.getEntity();
if (entity != null) {
    entity = new BufferedHttpEntity(entity);
}
```
+ 生产Entity content  
HttpClient provides several classes that can be used to efficiently stream out content throught HTTP connections. Instances of those classes can be associated with entity enclosing requests such as POST and PUT in order to enclose entity content into outgoing HTTP requests. HttpClient provides several classes for most common data containers such as string, byte array, input stream, and file: StringEntity, ByteArrayEntity, InputStreamEntity, and FileEntity.  
```
File file = new File("somefile.txt");
FileEntity entity = new FileEntity(file, 
    ContentType.create("text/plain", "UTF-8"));        

HttpPost httppost = new HttpPost("http://localhost/action.do");
httppost.setEntity(entity);
```

## Response Handlers
The simplest and the most convenient way to handle responses is by using the ResponseHandler interface, which includes the handleResponse(HttpResponse response) method. This method completely relieves the user from having to worry about connection management. When using a ResponseHandler, HttpClient will automatically take care of ensuring release of the connection back to the connection manager regardless whether the request execution succeeds or causes an exception.    
处理response最简单方便的方式是使用**ResponseHandler**接口，它包含了一个**handleResponse(HttpResponse response)**方法，这个方法能够让用户完全不要担心连接的管理，当使用了ResponseHandler，HttpClient 将自动确保释放连接到连接管理器中，而不管请求执行是否成功或引发异常。  

```
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpGet httpget = new HttpGet("http://localhost/json");

ResponseHandler<MyJsonObject> rh = new ResponseHandler<MyJsonObject>() {

    @Override
    public JsonObject handleResponse(
            final HttpResponse response) throws IOException {
        StatusLine statusLine = response.getStatusLine();
        HttpEntity entity = response.getEntity();
        if (statusLine.getStatusCode() >= 300) {
            throw new HttpResponseException(
                    statusLine.getStatusCode(),
                    statusLine.getReasonPhrase());
        }
        if (entity == null) {
            throw new ClientProtocolException("Response contains no content");
        }
        Gson gson = new GsonBuilder().create();
        ContentType contentType = ContentType.getOrDefault(entity);
        Charset charset = contentType.getCharset();
        Reader reader = new InputStreamReader(entity.getContent(), charset);
        return gson.fromJson(reader, MyJsonObject.class);
    }
};
MyJsonObject myjson = client.execute(httpget, rh);
```

## HttpClientContext 
+ 最初，HTTP是被设计成无状态的，面向请求-响应的协议。然而，现实世界中的应用程序经常需要通过一些逻辑相关的请求-响应交换来保持状态信息。 为了使应用程序能够维持一个过程状态， HttpClient允许HTTP请求在一个特定的执行上下文中来执行--称为HTTP上下文。如果相同的上下文在连续请求之间重用，那么多种逻辑相关的请求可以参与到一个逻辑会话中。HTTP上下文功能和java.util.Map<String,Object>很相似。 它仅仅是任意命名参数值的集合。应用程序可以在请求之前填充上下文属性，也可以在执行完成之后来检查上下文属性。  
+ HttpContext能够包含任意的对象，因此在两个不同的线程中共享上下文是不安全的，建议每个线程都一个它自己执行的上下文。  
+ 在HTTP请求执行的这一过程中， HttpClient添加了下列属性到执行上下文中：  
   + HttpConnection实例代表连接到目标服务器的当前连接。  
   + HttpHost实例代表连接到目标服务器的当前连接。  
   + HttpRoute实例代表了完整的连接路由。  
   + HttpRequest实例代表了当前的HTTP请求。最终的HttpRequest对象在执行上下文中总是准确代表了状态信息，因为它已经发送给了服务器。每个 默认的HTTP/1.0 和 HTTP/1.1使用相对的请求URI，可是，请求以non-tunneling模式通过代理发送时，URI会是绝对的。    
   + HttpResponse实例代表当前的HTTP响应。  
   + java.lang.Boolean对象是一个标识，它标志着当前请求是否完整地传输给连接目标。  
   + RequestConfig代表当前请求配置。  
   + java.util.List<URI>对象代表一个含有执行请求过程中所有的重定向地址。  

```

/**
 * This example demonstrates the use of a local HTTP context populated with
 * custom attributes.
 */
public class ClientCustomContext {
 
    public final static void main(String[] args) throws Exception {
        CloseableHttpClient httpclient = HttpClients.createDefault();
        try {
            // Create a local instance of cookie store
            CookieStore cookieStore = new BasicCookieStore();
 
            // Create local HTTP context
            HttpClientContext localContext = HttpClientContext.create();
            // Bind custom cookie store to the local context
            localContext.setCookieStore(cookieStore);
 
            HttpGet httpget = new HttpGet("http://localhost/");
            System.out.println("Executing request " + httpget.getRequestLine());
 
            // Pass local context as a parameter
            CloseableHttpResponse response = httpclient.execute(httpget, localContext);
            try {
                System.out.println("----------------------------------------");
                System.out.println(response.getStatusLine());
                List<Cookie> cookies = cookieStore.getCookies();
                for (int i = 0; i < cookies.size(); i++) {
                    System.out.println("Local cookie: " + cookies.get(i));
                }
                EntityUtils.consume(response.getEntity());
            } finally {
                response.close();
            }
        } finally {
            httpclient.close();
        }
    }
 
}

```

## HttpRequestInterceptor
+ HTTP协议拦截器是一个实现了HTTP协议特定方面的程序。通常协议拦截器将作用于报文的一个特定的首部或一组相关的首部。或者添加一个特定的首部或一组相关的首部到将要发送的报文中。协议拦截器也可以操作报文内含的实体--显而易见的内容解压/压缩就是一个好的例子。包装实体类使用了装饰模式对原始的实体进行装饰。几个协议拦截器能够结合构成一个逻辑单元。

+ 协议拦截器能够通过共享信息来合作--比如处理状态--通过HTTP上下文。协议拦截器使用HTTP上下文为一次请求或几个关联请求储存一个处理状态。

+ 几个拦截器中被执行的顺序不依靠一个特别的执行上下文状态。如果这些拦截器具有相具有依赖关系，就必须以一个特定的顺序执行。比如希望他们以某个顺序执行，就必须以相同的序列加到协议进程中。

+ 协议拦截器必须被实现为线程安全的。类似于servlet，协议拦截器将不会使用多个实例变量，除非访问的这些变量是同步的。

```
CloseableHttpClient httpclient = HttpClients.custom()
        .addInterceptorLast(new HttpRequestInterceptor() {

            public void process(
                    final HttpRequest request,
                    final HttpContext context) throws HttpException, IOException {
                AtomicInteger count = (AtomicInteger) context.getAttribute("count");
                request.addHeader("Count", Integer.toString(count.getAndIncrement()));
            }

        })
        .build();

AtomicInteger count = new AtomicInteger(1);
HttpClientContext localContext = HttpClientContext.create();
localContext.setAttribute("count", count);

HttpGet httpget = new HttpGet("http://localhost/");
for (int i = 0; i < 10; i++) {
    CloseableHttpResponse response = httpclient.execute(httpget, localContext);
    try {
        HttpEntity entity = response.getEntity();
    } finally {
        response.close();
    }
}

```


## 异常处理
+ HttpClient 能够抛出两种类型的异常：
   + java.io.IOException ：在 I/O 失败时，如socket连接超时或被重置的异常；
   + HttpException：标志 HTTP 请求失败的信号，如违反 HTTP 协议。  
通常 I/O 错误被认为是非致命的和可以恢复的，而 HTTP 协议错误，则被认为是致命的而且是不能自动恢复的。请注意HttpClient实现了可抛出异常HttpExceptions为ClientProtocolException，也是 java.io.IOException的子类。这使HttpClient使用者能够在一个单一的catch子句中处理 IOException 和HttpException。

+ 为了能够使用自定义异常的恢复机制，你必须提供一个HttpRequestRetryHandler接口的实现。  
```
HttpRequestRetryHandler myRetryHandler = new HttpRequestRetryHandler() {

    public boolean retryRequest(
            IOException exception,
            int executionCount,
            HttpContext context) {
        if (executionCount >= 5) {
            // Do not retry if over max retry count
            return false;
        }
        if (exception instanceof InterruptedIOException) {
            // Timeout
            return false;
        }
        if (exception instanceof UnknownHostException) {
            // Unknown host
            return false;
        }
        if (exception instanceof ConnectTimeoutException) {
            // Connection refused
            return false;
        }
        if (exception instanceof SSLException) {
            // SSL handshake exception
            return false;
        }
        HttpClientContext clientContext = HttpClientContext.adapt(context);
        HttpRequest request = clientContext.getRequest();
        boolean idempotent = !(request instanceof HttpEntityEnclosingRequest);
        if (idempotent) {
            // Retry if the request is considered idempotent
            return true;
        }
        return false;
    }

};
CloseableHttpClient httpclient = HttpClients.custom()
        .setRetryHandler(myRetryHandler)
        .build();
```
+ 请注意你可以使用StandardHttpRequestRetryHandler代替默认使用的，以便处理那些被RFC-2616定义为幂等的并且能够安全的重试的请求方法。方法有：GET, HEAD, PUT, DELETE, OPTIONS, and TRACE。


## 终止请求
+ 在一些情况下，由于目标服务器的高负载或客户端有很多同时的请求发出，那么 HTTP 请求会在预期的时间内执行失败。 这时，有必要过早地中止请求，解除在 I/O 执行中的线程锁。 HttpClient 执行时，可以在任意阶段通过调用HttpUriRequest#abort()方法中止请求。 这个方法是线程安全的，而且可以从任意线程中调用。当一个 HTTP 请求被中止时，它的执行线程--就封锁在 I/O 操作中了--而且保证通过抛出InterruptedIOException异常来解锁。

## 重定向处理
+ HttpClient自动处理所有类型的重定向。除了那些由 HTTP 规范明令禁止的，比如需要用
户干预的。参考其它（状态码 303）POST 和 PUT 请求的重定向转换为符合 HTTP 规范要求的 GET请求。你可以使用一个重定向策略，来突破POST方法自动重定向的限制（POST自动重定向为HTTP规范强加）。

```
LaxRedirectStrategy redirectStrategy = new LaxRedirectStrategy();
CloseableHttpClient httpclient = HttpClients.custom()
        .setRedirectStrategy(redirectStrategy)
        .build();
```

## 连接管理
+ HTTP 连接是复杂的，有状态的，非线程安全的对象，它需要恰当的管理以便正确地执行功能。 “HTTP 连接”一次仅只能由一个执行线程来使用。 HttpClient 采用一个特殊实体来管理访问 HTTP 连接，这被称为 HTTP 连接管理器，ClientConnectionManager接口就是代表。HTTP 连接管理器的目的是作为工厂创建新的 HTTP 连接，管理持久连接的生命周期和同步访问持久连接（确保同一时间仅有一个线程可以访问一个连接）。内部的 HTTP 连接管理器使用 OperatedClientConnection 实例，这个实例为真正的连接扮演了一个代理，来管理连接状态和控制I/O操作的执行。如果一个管理的连接被释放或者被使用者明确地关闭，潜在的连接就会从它的代理分离，退回到管理器中。尽管“服务消费者”仍然保存一个代理实例的引用。它也不能执行任何I/O操作、有意或无意地改变真实连接的状态。

### BasicHttpClientConnectionManager
+ BasicHttpClientConnectionManager是一个简单的连接管理器，它保持一次只有一个连接。尽管这个方法是线程安全的，它也应该一次使用一个线程。BasicHttpClientConnectionManager将会城尝试在同一个路由中随后的请求使用同一个连接.如果持续的连接不匹配连接的请求，他将会关闭现有连接并为给定的路由重新打开。如果连接已经被分配，将会抛出java.lang.IllegalStateException异常，

### PoolingHttpClientConnectionManager
+ 配备了连接池管理器时，比如 PoolingClientConnectionManager， HttpClient 可以被用使用多线程来同时执行多个请求。
+ 这是一个管理客户端连接更复杂的实现。它也为执行多线程的连接请求提供服务。对于每个基本的路由，连接都是池管理的。对于路由的请求，管理器在池中有可用的持久性连接，将被从池中取出连接服务，而不是创建一个新的连接。
+ 对于每一个基本路由(通过多个步骤和跳连接到目标主机称为一个基本路由)，PoolingHttpClientConnectionManager保持着一个最大限制的连接数。默认对每个给定路由将会创建不超过2个的并发连接，一共不会超过 20 个连接。对于真实世界的许多程序，连接数太少了，特别是他们为其服务使用HTTP协议作为传输协议时。
```
PoolingHttpClientConnectionManager cm = new PoolingHttpClientConnectionManager();
// 最大的连接数
cm.setMaxTotal(200);
// 每个路由的最大连接数
cm.setDefaultMaxPerRoute(20);
// 连接到 localhost:80 最多有50个连接
HttpHost localhost = new HttpHost("locahost", 80);
cm.setMaxPerRoute(new HttpRoute(localhost), 50);

CloseableHttpClient httpClient = HttpClients.custom()
        .setConnectionManager(cm)
        .build();
```
+ 如果对于给定路由的所有连接都被使用了，那么连接的请求将会阻塞，直到一个连接被释放回连接池。 它可以通过设置'http.conn-manager.timeout'为一个正数来保证连接管理器不会在连接请求执行时无限期的被阻塞。 如果连接请求不能在给定的时间内被响应，将会抛出ConnectionPoolTimeoutException 异常。


## HTTP Cookie
Cookie 是 HTTP 代理和目标服务器可以交流保持会话的状态信息的令牌或小的数据包。  
Cookie 是浏览器缓存(储存在用户本地终端上的数据)  
目前普遍是通过cookie和session技术来实现记录访问者的一些基本信息

# 4.HTTP 认证

+ HttpClient provides full support for authentication schemes defined by the HTTP standard specification as well as a number of widely used non-standard authentication schemes such as NTLM and SPNEGO.  
HttpClient提供对由HTTP标准规范定义的认证模式的完全支持。还支持一些非标准的但是被广泛使用的认证模式，如：NTLM、SPNEGO

## 4.1. User credentials (用户凭证)
+ Any process of user authentication requires a set of credentials that can be used to establish user identity. In the simplest form user credentials can be just a user name / password pair. UsernamePasswordCredentials represents a set of credentials consisting of a security principal and a password in clear text. This implementation is sufficient for standard authentication schemes defined by the HTTP standard specification.   
任何用户身份验证的过程都需要一组可以用于建立用户身份的凭据。用户凭证的最简单的形式可以仅仅是用户名/密码对。UsernamePasswordCredentials代表了一组包含安全规则和明文密码的凭据。这个实现对由HTTP标准规范中定义的标准认证模式是足够的。 
```
UsernamePasswordCredentials creds = new UsernamePasswordCredentials("user", "pwd");
```
+ NTCredentials is a Microsoft Windows specific implementation that includes in addition to the user name / password pair a set of additional Windows specific attributes such as the name of the user domain. In a Microsoft Windows network the same user can belong to multiple domains each with a different set of authorizations.  
NTCredentials是微软Windows指定的实现，它包含了除了用户名/密码对外，一组额外的Windows指定的属性，比如用户域名的名字，比如在微软的Windows网络中，相同的用户使用不同设置的认证可以属于不同的域。
```
NTCredentials creds = new NTCredentials("user", "pwd", "workstation", "domain");
```
## 4.2. Authentication schemes (认证模式)
+ The AuthScheme interface represents an abstract challenge-response oriented authentication scheme. An authentication scheme is expected to support the following functions:AuthScheme接口代表了抽象的，面向挑战-响应的认证模式。一个认证模式期望支持如下的功能
  + Parse and process the challenge sent by the target server in response to request for a protected resource.解析和处理由目标服务器在对受保护资源请求的响应中发回的挑战
  + Provide properties of the processed challenge: the authentication scheme type and its parameters, such the realm this authentication scheme is applicable to, if available.提供处理挑战的属性：认证模式类型和它的参数，如果可用，比如这个认证模型可应用的领域。
  + Generate the authorization string for the given set of credentials and the HTTP request in response to the actual authorization challenge.对给定的凭证组和HTTP请求对响应真实认证挑战生成认证字符串。


## 4.3. Credentials provider (认证凭据provider)
+ Credentials providers are intended to maintain a set of user credentials and to be able to produce user credentials for a particular authentication scope. Authentication scope consists of a host name, a port number, a realm name and an authentication scheme name. When registering credentials with the credentials provider one can provide a wild card (any host, any port, any realm, any scheme) instead of a concrete attribute value. The credentials provider is then expected to be able to find the closest match for a particular scope if the direct match cannot be found.  
凭据提供器意来维护一组用户凭据，还有能够对特定认证范围生产用户凭据。认证范围包括主机名，端口号，领域名称和认证模式名称。当使用凭据提供器来注册凭据时，我们可以提供一个通配符（任意主机，任意端口，任意领域，任意模式）来替代确定的属性值。如果直接匹配没有发现，凭据提供器期望被用来发现最匹配的特定范围。  

HttpClient can work with any physical representation of a credentials provider that implements the CredentialsProvider interface. The default CredentialsProvider implementation called BasicCredentialsProvider is a simple implementation backed by a java.util.HashMap.  
HttpClient可以和任意实现了CredentialsProvider接口的凭据提供器的物理代表一同工作。默认的CredentialsProvider实现被称为BasicCredentialsProvider，它是简单的凭借java.util.HashMap的实现。

## 4.4. HTTP authentication and execution context (HTTP认证和执行上下文)
HttpClient依赖于AuthState类来跟踪关于认证过程状态的详细信息。在HTTP请求执行过程中，HttpClient创建2个AuthState的实例：一个对于目标主机认证，另外一个对于代理认证。如果目标服务器或代理需要用户认证，那么各自的AuthState实例将会被在认证处理过程中使用的AuthScope(包含服务器信息)，AuthScheme(包含认证模式，是Basic或者Digest)和Crednetials(用户名密码)来填充。AuthState可以被检查来找出请求的认证是什么类型的，是否匹配AuthScheme的实现，是否凭据提供器对给定的认证范围去找用户凭据。

## 4.5. Caching of authentication data
As of version 4.1 HttpClient automatically caches information about hosts it has successfully authenticated with. Please note that one must use the same execution context to execute logically related requests in order for cached authentication data to propagate from one request to another. Authentication data will be lost as soon as the execution context goes out of scope.  
HttpClient自动缓存成功认证的服务器信息。请注意必须使用相同的执行上下文来顺序执行逻辑上相关的请求，才能将缓存的认证信息从一个请求传给下一个请求。一单执行上下文超出范围，认证信息将会丢失。



## 4.6. Preemptive authentication
HttpClient does not support preemptive authentication out of the box, because if misused or used incorrectly the preemptive authentication can lead to significant security issues, such as sending user credentials in clear text to an unauthorized third party. Therefore, users are expected to evaluate potential benefits of preemptive authentication versus security risks in the context of their specific application environment.  
HttpClient不支持开箱的抢占认证，因为滥用或重用不正确的抢占认证可能会导致严重的安全问题，比如将用户凭据以明文形式发送给未认证的第三方。因此，用户期望评估抢占认证和在它们只能应用程序环境内容安全风险潜在的好处，而且要求使用如协议拦截器的标准HttpClient扩展机制添加对抢占认证的支持。  

Nonetheless one can configure HttpClient to authenticate preemptively by prepopulating the authentication data cache.


## Basic认证过程
基本认证步骤：
1、客户端访问一个受http基本认证保护的资源。
2、服务器返回401状态，要求客户端提供用户名和密码进行认证。（验证失败的时候，响应头会加上WWW-Authenticate: Basic realm="请求域"。）
401 Unauthorized
WWW-Authenticate： Basic realm="WallyWorld"
3、客户端将输入的用户名密码用Base64进行编码后，采用非加密的明文方式传送给服务器。
Authorization: Basic xxxxxxxxxx.
4、服务器将Authorization头中的用户名密码解码并取出，进行验证，如果认证成功，则返回相应的资源。如果认证失败，则仍返回401状态，要求重新进行认证。