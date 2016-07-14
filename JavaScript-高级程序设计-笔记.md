# 第六章 面向对象的程序设计  
1. 对象属性：  
Object.keys() 获取对象的可枚举属性，不包括原型对象上的属性  
Object.getOwnPropertyNames() 获取所有属性，包括不可枚举  
for in  可枚举属性，包括原型上的属性  

# 事件  
1. 事件捕获、事件触发、事件冒泡三各阶段；ie8以及之前版本支持冒泡，不支持捕获
2. onclick addEventListener attachEvent  
onclick 兼容各个版本浏览器.例： `element.onclick=function(){alert(this);} element.onclick=null` 事件在冒泡阶段触发;function的作用域是触发事件的element；只能加一个onclick   
addEventListener 兼容ie9以及之后和其他浏览器，**事件名称click，load**，`element.addEventListener('click',function(e){},false),element.removeEventListener('click',function,false)`;第三个参数为false时在冒泡阶段除非，true则在捕获阶段触发。响应函数的作用域为触发事件的element;解除事件响应需要参数一模一样（此时第二个参数不可以使用匿名函数）。  可以加多个onclick事件
attachEvent：ie8和opera；**事件名称需要加on，如onclick，onload**；例：`element.attachEvent('onclick',function(){});detachEvent('onclick',function(){})`;响应函数的作用域是全局对象，window。同样需要移除事件时，需要保持参数一致，不可以使用匿名函数；可以加多个onclick事件。  
兼容写法：  
`var EventUtil={`  
 `addHandler: function(element,type,handler){`  
 `if (element.addEventListener){`  
 `element.addEventListener(type,handler,false);`    
 `}else if(element.attachEvent){`  
 ` element.attachEvent("on"+type,handler);`  
 `}else{`  
 ` element['on'+type]=handler;`  
 `},`  
 `removeHanlder: function(element,type,handler){`  
  ` if(element.removeEventListener){`  
  `element.removeEventListener(type,handler,false);`  
  `}else if(element.detachEvent){`  
  ` element.detachEvent('on'+type,handler);`  
  `}else{`  
  `element['on'+type]=null;`
  `}`  
}`  
