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