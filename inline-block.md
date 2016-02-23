**IE6、7 并不是不支持 inline-block，只是 block 元素需要做一些处理来达到 inline-block 的效果**
`display:inline-block; /* 现代浏览器 +IE6、7 inline 元素 */`  
`*display:inline; /* IE6、7 block 元素 */`  
`*zoom:1;`  
1.解决inline-block间隙方法一，列表项不换行，或者空格，制表符如`<li></li><li></li>`  
1.去除 inline-block 空隙终极解决方案（2012年8月17日更新）

`.dib-wrap {`  
`font-size:0;/* 所有浏览器 */`  
`*word-spacing:-1px;/* IE6、7 */`  
`}`  
`.dib-wrap .dib{`  
`font-size: 12px;`  
`letter-spacing: normal;`  
`word-spacing: normal;`  
`vertical-align:top;`  
`}`  
`@media screen and (-webkit-min-device-pixel-ratio:0){`  
`/* firefox 中 letter-spacing 会导致脱离普通流的元素水平位移 */`  
`.dib-wrap{`  
`letter-spacing:-5px;/* Safari 等不支持字体大小为 0 的浏览器, N 根据父级字体调节*/`  
`}`  
`}`  
`.dib {`  
`display: inline-block;`  
`*display:inline;`  
`*zoom:1;`  
`}`  