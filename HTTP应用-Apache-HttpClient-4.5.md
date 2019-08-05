## 参考文档
http://hc.apache.org/httpcomponents-client-4.5.x/tutorial/html/fundamentals.html  
http://www.360doc.com/content/15/1111/11/7826390_512298216.shtml

## HttpClient
+ HttpClient is expected to transmit the request to the target server return a corresponding response object, or throw an exception if execution was unsuccessful.    
HttpClient是用于将Http请求发给服务端并获取反馈结果。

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




