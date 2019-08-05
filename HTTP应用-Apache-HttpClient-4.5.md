## HttpClient
HttpClient is expected to transmit the request to the target server return a corresponding response object, or throw an exception if execution was unsuccessful.  
HttpClient是用于将Http请求发给服务端并获取反馈结果。

## HTTP request
HttpClient supports out of the box all HTTP methods defined in the HTTP/1.1 specification: GET, HEAD, POST, PUT, DELETE, TRACE and OPTIONS. There is a specific class for each method type.: HttpGet, HttpHead, HttpPost, HttpPut, HttpDelete, HttpTrace, and HttpOptions.  
HTTP 1.1中定义的操作类型(GET, HEAD, POST, PUT, DELETE, TRACE and OPTIONS)都提供了特定的类支持(HttpGet, HttpHead, HttpPost, HttpPut, HttpDelete, HttpTrace, and HttpOptions)  
'''
HttpGet httpget = new HttpGet(
     "http://www.google.com/search?hl=en&q=httpclient&btnG=Google+Search&aq=f&oq=");
'''


