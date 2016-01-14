# JSONP
前面已经提到，同源策略不阻止将动态脚本元素插入文档中。也就是说，可以动态插入来自不同域的 JavaScript，并且这些域都携带 JSON 数据。这其实 是真正的 JSONP（JSON with Padding）：打包在函数调用中的 JSON 数据。注意，为了完成该操作，Web 页面必须在插入时具有已经定义好的回调函数，也就是我们例子中的 showPrice()。   
ticker.js  
`showPrice({symbol: 'IBM', price: 91.42});`  
`现在改变 Web 页面中的脚本，使其和清单 3 一样。`  
`清单 3. 动态 JavaScript 插入代码`  
`<script type="text/javascript">`  
`// This is our function to be called with JSON data`  
`function showPrice(data) {`  
    `alert("Symbol: " + data.symbol + ", Price: " + data.price);`  
`}`  
`var url = “ticker.js”; // URL of the external script`  
`// this shows dynamic script insertion`  
`var script = document.createElement('script');`  
`script.setAttribute('src', url);`  

`// load the script`  
`document.getElementsByTagName('head')[0].appendChild(script); `  
`</script>`  

所谓的 **JSONP 服务**（或 Remote JSON Service）是一种带有附加功能的 Web 服务，该功能支持在特定于用户的函数调用中打包返回的 JSON 数据。这种方法依赖于接受回调函数名作为请求参数的远程服务。然后该服务生成对该函数的调用，将 JSON 数据作为参数传递，在到达客户端时将其插入 Web 页面并开始执行。
## Jquery 支持JSONP
`jQuery.getJSON(url+"&callback=?", function(data) {`  
    `alert("Symbol: " + data.symbol + ", Price: " + data.price);`  
`});`  


# CORS
跨域资源共享（CORS ）是一种网络浏览器的技术规范，它为Web服务器定义了一种方式，允许网页从不同的域访问其资源。而这种访问是被同源策略所禁止的。CORS系统定义了一种浏览器和服务器交互的方式来确定是否允许跨域请求。 它是一个妥协，有更大的灵活性，但比起简单地允许所有这些的要求来说更加安全。

`function createCORSRequest(method, url) {  `  
  `var xhr = new XMLHttpRequest();  `  
  `if ("withCredentials" in xhr) {  `  
    `// 此时即支持CORS的情况  `  
    `// 检查XMLHttpRequest对象是否有“withCredentials”属性  `  
    `// “withCredentials”仅存在于XMLHTTPRequest2对象里  `  
    `xhr.open(method, url, true);  `  
   
  `} else if (typeof!= "undefined") {  `  
   
    `// 否则检查是否支持XDomainRequest，IE8和IE9支持  `  
    `// XDomainRequest仅存在于IE中，是IE用于支持CORS请求的方式  `  
    `xhr = new XDomainRequest();  `  
    `xhr.open(method, url);  `  
   
  `} else {  `  
   
    `// 否则，浏览器不支持CORS  `  
    `xhr = null;  `  
   
  `}  `  
  `return xhr;  `  
`}  `  
   
`var xhr = createCORSRequest('GET', url);  `  
`if (!xhr) {  `
  `throw new Error('CORS not supported');  `  
`}`  
服务器端对于CORS的支持，主要就是通过设置Access-Control-Allow-Origin来进行的。如果浏览器检测到相应的设置，就可以允许Ajax进行跨域的访问。

Apache：Apache需要使用mod_headers模块来激活HTTP头的设置，它默认是激活的。你只需要在Apache配置文件的<Directory>, <Location>, <Files>或<VirtualHost>的配置里加入以下内容即可：

`Header set Access-Control-Allow-Origin *`  

# 方向代理  
# PreFlight Request
# HTTP
# 浏览器安全机制