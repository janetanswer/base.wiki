https://blog.csdn.net/qijiqiguai/article/details/76929203  


# 核心类

## CloseableHttpClient




## HttpClients && HttpClientBuilder
HttpClientBuilder
    private HttpRequestExecutor requestExec;
    private HostnameVerifier hostnameVerifier;
    private LayeredConnectionSocketFactory sslSocketFactory;
    private SSLContext sslContext;
    private HttpClientConnectionManager connManager;
    private boolean connManagerShared;
    private SchemePortResolver schemePortResolver;
    private ConnectionReuseStrategy reuseStrategy;
    private ConnectionKeepAliveStrategy keepAliveStrategy;
    private AuthenticationStrategy targetAuthStrategy;
    private AuthenticationStrategy proxyAuthStrategy;
    private UserTokenHandler userTokenHandler;
    private HttpProcessor httpprocessor;
    private DnsResolver dnsResolver;

    private LinkedList<HttpRequestInterceptor> requestFirst;
    private LinkedList<HttpRequestInterceptor> requestLast;
    private LinkedList<HttpResponseInterceptor> responseFirst;
    private LinkedList<HttpResponseInterceptor> responseLast;

    private HttpRequestRetryHandler retryHandler;
    private HttpRoutePlanner routePlanner;
    private RedirectStrategy redirectStrategy;
    private ConnectionBackoffStrategy connectionBackoffStrategy;
    private BackoffManager backoffManager;
    private ServiceUnavailableRetryStrategy serviceUnavailStrategy;
    private Lookup<AuthSchemeProvider> authSchemeRegistry;
    private Lookup<CookieSpecProvider> cookieSpecRegistry;
    private Map<String, InputStreamFactory> contentDecoderMap;
    private CookieStore cookieStore;
    private CredentialsProvider credentialsProvider;
    private String userAgent;
    private Collection<? extends Header> defaultHeaders;
    private SocketConfig defaultSocketConfig;
    private ConnectionConfig defaultConnectionConfig;
    private RequestConfig defaultRequestConfig;


    private boolean systemProperties;
    private boolean redirectHandlingDisabled;
    private boolean automaticRetriesDisabled;
    private boolean contentCompressionDisabled;
    private boolean cookieManagementDisabled;
    private boolean authCachingDisabled;
    private boolean connectionStateDisabled;

    private long connTimeToLive = -1;
    private TimeUnit connTimeToLiveTimeUnit = TimeUnit.MILLISECONDS;

    private List<Closeable> closeables;

    private PublicSuffixMatcher publicSuffixMatcher;

### HttpRequest和HttpResponse处理
- HttpRequestInterceptor(#process):接口。每个实现类用于处理HttpRequest协议的一部分，如RequestClientConnControl、RequestAuthCache、RequestAddCookies等。
- HttpResponseInterceptor(#process):接口。每个实现类用于处理HttpResponse协议的一部分，如RequestAcceptEncoding、RequestAuthCache等。

```
/**
     * Processes a request.
     * On the client side, this step is performed before the request is
     * sent to the server. On the server side, this step is performed
     * on incoming messages before the message body is evaluated.
     *
     * @param request   the request to preprocess
     * @param context   the context for the request
     *
     * @throws HttpException in case of an HTTP protocol violation
     * @throws IOException in case of an I/O error
     */
    void process(HttpRequest request, HttpContext context)
        throws HttpException, IOException;
```
- HttpProcessor:接口，继承了HttpRequestInterceptor和HttpResponseInterceptor。说明整个process过程就是要进行HttpRequest和HttpResponse处理。它有一个实现类：ImmutableHttpProcessor，这个实现类含有final的HttpRequestInterceptor数组和HttpResponseInterceptor数组，整个process过程就是将所有的HttpRequestInterceptor和HttpResponseInterceptor都process一遍。
```
/**
 * HTTP protocol processor is a collection of protocol interceptors that
 * implements the 'Chain of Responsibility' pattern, where each individual
 * protocol interceptor is expected to work on a particular aspect of the HTTP
 * protocol the interceptor is responsible for.
 * <p>
 * Usually the order in which interceptors are executed should not matter as
 * long as they do not depend on a particular state of the execution context.
 * If protocol interceptors have interdependencies and therefore must be
 * executed in a particular order, they should be added to the protocol
 * processor in the same sequence as their expected execution order.
 * <p>
 * Protocol interceptors must be implemented as thread-safe. Similarly to
 * servlets, protocol interceptors should not use instance variables unless
 * access to those variables is synchronized.
 *
 * @since 4.0
 */
public interface HttpProcessor
    extends HttpRequestInterceptor, HttpResponseInterceptor {

    // no additional methods
}
```

- 各拦截器上都有注解：@Contract(threading = ThreadingBehavior.IMMUTABLE) 同时Process方法所有的参数都是final型的。确保拦截器不会对原始对象做替换。


### 调用过程的处理
- ClientExecChain：核心接口

```
CloseableHttpResponse execute(
            HttpRoute route,                     //The route for a request.
            HttpRequestWrapper request,          //HttpRequest
            HttpClientContext clientContext,     //执行环境，本质上是一个Map，用于存储不同信息
            HttpExecutionAware execAware)        //Interface to be implemented by any object that wishes to be notified of
 * blocking I/O operations that could be cancelled.
throws IOException, HttpException;
```
- 主要实现类：MainClientExec/MinimalClientExec  包含的对象分为以下几类：
  - ConnectionKeepAliveStrategy(I)
  - HttpClientConnectionManager(I)
  - ConnectionReuseStrategy(I)
  - HttpRequestExecutor(C)
  - HttpProcessor(I):处理HttpRequest、HttpResponse
- MainClientExec还包含：AuthenticationStrategy、HttpRouteDirector、UserTokenHandler


- 实现类：MainClientExec  
[httpclient源码分析之MainClientExec](https://www.cnblogs.com/shoren/p/httpclient-MainClientExec.html)

- 实现类：MinimalClientExec  




- 实现类：BackoffStrategyExec

- 实现类：ServiceUnavailableRetryExec

- 实现类：RedirectExec

- 实现类：RetryExec





  - Strategy: 请求过程中各中处理的应对方法，最终都会汇聚到Exec，再加入到execChain中。
  - Handler：处理器，用于执行特定的处理
  - Builder, Factory: 生成器，其中Factory倾向于简单的生产，而Builder倾向于很复杂的创建过程
  - Context：执行环境，本质上是一个Map，用于存储不同信息
  - Manager: 管理器，让对象执行核心功能，而对象本身则被Manager托管，比如生成、初始化、池化等
  - Provider：某种对象的提供者
  - Operator：执行者
  - Resolver：某种信息的提供者
  - Registry：本质上是一个Map, 用于注册不同的对象 


