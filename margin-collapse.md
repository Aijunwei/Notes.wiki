Collapsing margin，指的是毗邻的两个或多个外边距 (margin) 会合并成一个外边距，即外边距折叠。其中所说的 margin 毗邻，可以归结为以下两点：

1. 这两个或多个外边距没有被非空内容、padding、border或clear分隔开。

2. 这些margin都处于普通流(in-flow，非浮动元素，非定位元素)中。

B. 毗邻

是指没有被非空内容、padding、border或clear分隔开，说明其位置关系。注意一点，在没有被分隔开的情况下，一个元素margin-top会和它普通流中的第一个子元素(非浮动元素等)的margin-top相邻；只有在一个元素的height是”auto”的情况下，它的margin-bottom才会和它普通流中的最后一个子元素(非浮动元素等)的margin-bottom相邻。

C. 垂直方向

是指具体的方位，只有垂直方向的margin才会折叠，也就是说，水平方向的margin不会发生折叠的现象。

D. 折叠后margin的计算：  
1. 在margin都是正数的情况下，会取其中margin较大的值为最终 margin值。  
2. 参与折叠的margin中有正值，有负值。如果，毗邻的margin中有正值，同时存在负值会怎样呢？有正有负，先取出负margin中绝对值最大的，然后，和正marin值最大的magin，相加。   
3. 参与折叠的margin都是负值。`0-max（abs（margin-top,margin-bottom））`   

4. 浮动元素/inline-block的元素/绝对定位元素的margin不会和垂直方向上的其他元素的margin折叠

浮动元素的margin在垂直方向上也不会发生 margin折叠，即使和它相邻的子元素，也不会。

5. 创建了块级格式化内容的元素，不和它的子元素发生margin折叠 
 
4. 元素自身的margin-bottom和margin-top相邻时也会折叠  

自身margin-bottom和margin-top相邻，只能是自身内容为空，垂直方向上border、padding为0。例：  

`<div style="border:1px solid red; width:100px;"> `  
    `<div style="margin-top:100px;margin-bottom:50px;"></div> `  
`</div>`  
子div高度为0，margin-top和margin-bottom折叠为100px
 
https://www.w3.org/TR/2011/REC-CSS2-20110607/box.html