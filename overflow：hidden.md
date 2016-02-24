# overflow：hidden 清除浮动的原理
著作权归作者所有。
商业转载请联系作者获得授权，非商业转载请注明出处。
作者：xguang tie
链接：http://www.zhihu.com/question/30938856/answer/50109937
来源：知乎

1.BFC 全称是块级排版上下文，用于对块级元素排版，默认情况下只有根元素（body)一个块级上下文，但是如果一个块级元素 设置了float:left，overflow:hidden或position:absolute样式，就会为这个块级元素生成一个独立的块圾上下文，就像在window全局作用域内，声明了一个function就会生成 一个独立的作用域一样，新开僻的BFC像是开僻了一个新的小宇宙，使这个块圾元素内部的排版完全独立隔绝。  
2.独立的块级上下文可以包裹浮动流，全部浮动子元素也不会引起容器高度塌陷，也就是说包含块会把浮动元素的高度也计算在内，所以不用清除浮动来撑起高度。  


因为height: auto;的计算结果不是一定为0的。正常父元素包含浮动子元素，父元素的高度确实为0。但是父元素overflow:hidden;后，首先会计算height: auto;的真实高度，由于其触发了BFC，需要包含子元素，所以高度不是0，而是子元素高度。这时overflow:hidden;才起到隐藏作用，不过父元素高度足够大，所以子元素没有被隐藏。

ie6在父容器添加zoom：1

### 那么如何触发BFC呢？

float 除了none以外的值 
 
overflow 除了visible 以外的值（hidden，auto，scroll ） 
 
display (table-cell，table-caption，inline-block) 
 
position（absolute，fixed） 
 
fieldset元素