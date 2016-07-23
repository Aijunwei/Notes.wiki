# 闭包原理及应用  
1. 闭包的概念  
当function里嵌套function时，内部的function可以访问外部function里的变量。闭包就是能够读取其他函数内部变量的函数。  
2.怎么释放被闭包的变量内存   
由于闭包会使得函数中的变量都被保存在内存中，内存消耗很大，所以不能滥用闭包，否则会造成网页的性能问题，在IE中可能导致内存泄露。解决方法是，在退出函数之前，将不使用的局部变量全部删除。
3.闭包的用途  
它的最大用处有两个，一个是前面提到的可以读取函数内部的变量，另一个就是让这些变量的值始终保持在内存中。  
4.闭包使用场景 http://www.cnblogs.com/star-studio/archive/2011/06/22/2086493.html  
_使用闭包代替全局变量_  
`(function(){`  
`var test='test'`  
` function testFun(){`  
 ` console.log(test);`  
}`  
})()`  
_函数外或在其他函数中访问某一函数内部的参数_  
_在函数执行之前为要执行的函数提供具体参数_  
某些情况下，是无法为要执行的函数提供参数，只能在函数执行之前，提前提供参数。

有哪些情况是延迟执行？

如：`setTimeOut `

     `setInterval`

     `Ajax callbacks`

     `event handler[el.onclick=func 、 el.attachEvent("onclick",func)]`  
# 手写Function.bind  
if (!Function.prototype.bind) {
  Function.prototype.bind = function (oThis) {
    if (typeof this !== "function") {
      // closest thing possible to the ECMAScript 5
      // internal IsCallable function
      throw new TypeError("Function.prototype.bind - what is trying to be bound is not callable");
    }

    var aArgs = Array.prototype.slice.call(arguments, 1), 
        fToBind = this, 
        fNOP = function () {},
        fBound = function () {
          return fToBind.apply(this instanceof fNOP
                                 ? this
                                 : oThis || this,
                               aArgs.concat(Array.prototype.slice.call(arguments)));
        };

    fNOP.prototype = this.prototype;
    fBound.prototype = new fNOP();

    return fBound;
  };
}


`Function.prototype.bind = function(){ `
`var fn = this, args = Array.prototype.slice.call(arguments), object = args.shift(); `
`return function(){ `
`return fn.apply(object, `
`args.concat(Array.prototype.slice.call(arguments))); `
`}; `
`}; `   
# 手写数组快速排序/去重  
  　　(1)在数据集之中，选择一个元素作为"基准"(pivot)。  
    　(2)所有小于"基准"的元素，都移到"基准"的左边；所有大于"基准"的元素，都移到"基准"的右边。  
    　(3)对"基准"左边和右边的两个子集，不断重复第一步和第二步，直到所有子集只剩下一个元素为止。  
` var quickSort = function(arr) {`
    　　`if (arr.length <= 1) { return arr; }`
    　　`var pivotIndex = Math.floor(arr.length / 2);`
    　　`var pivot = arr.splice(pivotIndex, 1)[0];`
    　　`var left = [];`
    　　`var right = [];`
    　　`for (var i = 0; i < arr.length; i++){`
    　　　　`if (arr[i] < pivot) {`
    　　　　　　`left.push(arr[i]);`
    　　　　`} else {`
    　　　　　　`right.push(arr[i]);`
    　　　　`}`
    　　`}`
    　　`return quickSort(left).concat([pivot], quickSort(right));`
    `};`
_去重常用的三种方案：_  
1. 1.构建一个新的数组存放结果;for循环中每次从原数组中取出一个元素，用这个元素循环与结果数组对比;若结果数组中没有该元素，则存到结果数组中  
`Array.prototype.unique1 = function(){`
 `var res = [this[0]];`
 `for(var i = 1; i < this.length; i++){`
  `var repeat = false;`
  `for(var j = 0; j < res.length; j++){`
   `if(this[i] == res[j]){`
    `repeat = true;`
    `break;`
   `}`
  `}`
  `if(!repeat){`
   `res.push(this[i]);`
  `}`
 `}`
 `return res;`
`}`   
2.先将原数组进行排序;检查原数组中的第i个元素 与 结果数组中的最后一个元素是否相同，因为已经排序，所以重复元素会在相邻位置;如果不相同，则将该元素存入结果数组中  
`Array.prototype.unique2 = function(){`
 `this.sort(); //先排序`
 `var res = [this[0]];`
 `for(var i = 1; i < this.length; i++){`
  `if(this[i] !== res[res.length - 1]){`
   `res.push(this[i]);`
  `}`
 `}`
 `return res;`
`}`  
限制：这样求得结果也是排序过的  
3.创建一个新的数组存放结果；创建一个空对象；for循环时，每次取出一个元素与对象进行对比，如果这个元素不重复，则把它存放到结果数组中，同时把这个元素的内容作为对象的一个属性，并赋值为1，存入到第2步建立的对象中。  
说明：至于如何对比，就是每次从原数组中取出一个元素，然后到对象中去访问这个属性，如果能访问到值，则说明重复。 
hashtable的结构记录 是否重复，效率高。
`Array.prototype.unique3 = function(){`
 `var res = [];`
 `var json = {};`
 `for(var i = 0; i < this.length; i++){`
  `if(!json[this[i]]){`
   `res.push(this[i]);`
   `json[this[i]] = 1;`
  `}`
 `}`
 `return res;`
`}`  

# 跨域解决方案  
1.使用JSONP跨域  
利用script不受同源策略的限制，所以我们可以通过script标签引入一个js或者是一个其他后缀形式（如php，jsp等）的文件，此文件返回一个js函数的调用，如返回JSONP_getUsers(["paco","john","lili"])，也就是说此文件返回的结果调用了JSONP_getUsers函数，并且把["paco","john","lili"]传进去，这个["paco","john","lili"]是一个用户列表。那么如果此时我们的页面中有一个JSONP_getUsers函数，那么JSONP_getUsers就被调用到，并且传入了用户列表。此时就实现了在本域获取其他域数据的功能，也就是跨域。
实现例子如下：
`//本域为baidu.com  `  
`<script>  `  
    `function JSONP_getUsers(users){  `  
        `console.dir(users);  `  
    `}  `  
`</script>  `  
`//加载google.com的getUsers.php  `  
`<script src="http://www.google.com/getUsers.php"></script>  `  
`需要google.com提供支持，getUsers.php代码如下：`
`[html] view plain copy print?在CODE上查看代码片派生到我的代码片`
`<?php>  `
    `echo 'JSONP_getUsers(["paco","john","lili"])';//返回一个js函数的调用  `
`?>  `  
_jquery实现jsonp跨域_  
1)` $.getJSON("http://crossdomain.com/services.php?callback=?",  `
    `function(result) {  `
        `for(var i in result) {  `
            `alert(i+":"+result[i]);//循环输出a:1,b:2,etc.  `
        `}  `
    `});  `  
2)  `$.ajax({  `  
        `url:"http://crossdomain.com/services.php",  `  
        `dataType:'jsonp',  `  
        `data:'',  `  
        `jsonp:'callback',  `  
        `success:function(result) {  `  
            `for(var i in result) {  `  
                `alert(i+":"+result[i]);//循环输出a:1,b:2,etc.  `  
            `}  `  
        `},  `  
        `timeout:3000  `  
    `});  `  
3)  ` $.get('http://crossdomain.com/services.php?callback=?', {name: encodeURIComponent('tester')}, function (json) { for(var i in json) alert(i+":"+json[i]); }, 'jsonp');  `  
2. 跨域资源共享（CORS ）  
CORS是一个W3C标准，全称是"跨域资源共享"（Cross-origin resource sharing）。  
它允许浏览器向跨源服务器，发出XMLHttpRequest请求，从而克服了AJAX只能同源使用的限制。  
CORS需要浏览器和服务器同时支持。目前，所有浏览器都支持该功能，IE浏览器不能低于IE10。
整个CORS通信过程，都是浏览器自动完成，不需要用户参与。对于开发者来说，CORS通信与同源的AJAX通信没有差别，代码完全一样。浏览器一旦发现AJAX请求跨源，就会自动添加一些附加的头信息，有时还会多出一次附加的请求，但用户不会有感觉。
因此，实现CORS通信的关键是服务器。只要服务器实现了CORS接口，就可以跨源通信。
`function createCORSRequest(method, url) { `
`var xhr = new XMLHttpRequest(); `
`if ("withCredentials" in xhr) { `
`// 此时即支持CORS的情况 `
`// 检查XMLHttpRequest对象是否有“withCredentials”属性 `
`// “withCredentials”仅存在于XMLHTTPRequest level 2对象里 `
`} else { `
`// 否则检查是否支持XDomainRequest `
`// XDomainRequest仅存在于IE中，是IE用于支持CORS请求的方式 `
`xhr = new XDomainRequest(); `
`}`
`xhr.open(method, url, true); `
`xhr.send(); `
`xhr.onload = function(){`
`alert(xhr.responseText);`
`}`
`}`  
