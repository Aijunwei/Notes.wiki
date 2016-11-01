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

