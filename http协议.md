# http请求  
1. http请求由请求行，消息报头，请求正文组成，格式Method Request-URI HTTP-Version CRCF（回车换行），例如 GET / HTTP/1.1 CRCF 
eg：POST /reg.jsp HTTP/ (CRLF)  
Accept:image/gif,image/x-xbit,... (CRLF)  
...  
HOST:www.guet.edu.cn (CRLF)  
Content-Length:22 (CRLF)  
Connection:Keep-Alive (CRLF)  
Cache-Control:no-cache (CRLF)  
(CRLF)         //该CRLF表示消息报头已经结束，在此之前为消息报头  
user=jeffrey&pwd=1234  //此行以下为提交的数据   
# http响应  
1. 状态行、消息报头、响应正文  
状态行的格式：HTTP-Version Status-Code Reason-Phrase CRCF，例如：HTTP/1.1 200 OK （CRLF）   
2.状态码  
1XX 请求已接受，等待继续处理  
2XX 请求成功，接受、理解  
3XX 重定向--要完成请求还需要更进一步操作  
4XX 请求语法错误或者无法实现  
5XX 服务器不能处理客户端请求  
200 OK 客户端请求成功 
400 Bad Request 客户端请求语法错误，不能被服务器理解  
401 Unauthorized //请求未经授权，这个状态代码必须和WWW-Authenticate报头域一起使用  
403 Forbidden 服务器接到请求，但是拒绝提供服务  
404 Not Found /请求资源不存在，eg：输入了错误的URL  
500 Internal Server Error //服务器发生不可预期的错误  
503 Server Unavailable  //服务器当前不能处理客户端的请求，一段时间后可能恢复正常  

# http请求头 
1. Cache-Control 用于指定缓存指令，缓存指令是单向的（响应中出现的缓存指令在请求中未必会出现），且是独立的（一个消息的缓存指令不会影响另一个消息处理的缓存机制），HTTP1.0使用的类似的报头域为Pragma。  
