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
+ The entity is created when executing a request with enclosed content or when the request was successful and the response body is used to send the result back to the client.To read the content from the entity, one can either retrieve the input stream via the HttpEntity#getContent() method, which returns an java.io.InputStream, or one can supply an output stream to the HttpEntity#writeTo(OutputStream) method, which will return once all content has been written to the given stream.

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
+ When working with streaming entities, one can use the **EntityUtils#consume(HttpEntity)** method to ensure that the entity content has been fully consumed and the underlying stream has been closed.  
建议使用EntityUtils#consume(HttpEntity)方法来确保stream entity被消费和关闭了
```
StringEntity myEntity = new StringEntity("important message", 
   ContentType.create("text/plain", "UTF-8"));
System.out.println(EntityUtils.toString(myEntity));
```
+ There can be situations, however, when only a small portion of the entire response content needs to be retrieved and the performance penalty for consuming the remaining content and making the connection reusable is too high, in which case one can terminate the content stream by closing the response.
```
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpGet httpget = new HttpGet("http://localhost/");
CloseableHttpResponse response = httpclient.execute(httpget);
try {
    HttpEntity entity = response.getEntity();
    if (entity != null) {
        InputStream instream = entity.getContent();
        int byteOne = instream.read();
        int byteTwo = instream.read();
        // Do not need the rest
    }
} finally {
    response.close();
}
```
