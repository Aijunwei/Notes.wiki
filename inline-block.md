**IE6、7 并不是不支持 inline-block，只是 block 元素需要做一些处理来达到 inline-block 的效果**
`display:inline-block; /* 现代浏览器 +IE6、7 inline 元素 */`  
`*display:inline; /* IE6、7 block 元素 */`  
`*zoom:1;`  