#  srcset
`<h1><img sizes="100vw" srcset="wolf-400.jpg 400w, wolf-800.jpg 800w, wolf-1600.jpg 1600w"`  
     `src="wolf-400.jpg" alt="The rad wolf"></h1>`  
浏览器会根据sizes属性和w描述的值计算各个图片的有效像素密度，并且依据用户的屏幕的像素密度、缩放、以及网络情况等自动选择图片。  
https://html.spec.whatwg.org/multipage/embedded-content.html#embedded-content
`sizes="(max-width: 360px) calc(100vw - 20px), 128px"`表示当视区宽度不大于360像素时候，图片宽度为整个视区宽度减去20像素的大小；其他时候是128px。  
Chrome46 浏览器测试 有时候需要清款存才能切换图片（大图变小图时）

# Art direction-based selection
`<picture>`  
  `<source media="(min-width: 45em)" srcset="large.jpg">`  
  `<source media="(min-width: 32em)" srcset="med.jpg">`  
  `<img src="small.jpg" alt="The wolf runs through the snow.">`  
`</picture>`  

`<picture>` 
    `<source srcset="smaller_landscape.jpg" media="(max-width: 40em) and (orientation: landscape)">`  
    `<source srcset="smaller_portrait.jpg" media="(max-width: 40em) and (orientation: portrait)">`  
    `<source srcset="default_landscape.jpg" media="(min-width: 40em) and (orientation: landscape)">`  
    `<source srcset="default_portrait.jpg" media="(min-width: 40em) and (orientation: portrait)">`  
    `<img srcset="default_landscape.jpg" alt="My default image">`  
`</picture>`  


# 背景图响应式

`background-image:url(http://img02.taobaocdn.com/tps/i2/T10s3JXn4XXXXnbIAn-105-160.png);/* 普通屏幕 */`  
`background-image: -webkit-image-set(`  
    `url(http://img02.taobaocdn.com/tps/i2/T10s3JXn4XXXXnbIAn-105-160.png) 1x,`  
    `url(http://img04.taobaocdn.com/tps/i4/T1947tXmJhXXcCfooh-210-320.png) 2x);/* Retina */`   
# img 标签无src或者src=''，使用opacity的方式隐藏，border:0无效    
`   img[src=""],img:not([src]){

      opacity:0;

 }`