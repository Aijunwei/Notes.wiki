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
# CORS
# 方向代理
# PreFlight Request
# HTTP
# 浏览器安全机制
