# state暂时不支持使用Immutable；  
但是state里某一项的value值支持：  
否则在setState后会转化为plain object：https://github.com/facebook/react/issues/3303  
# 如题,开发过程中发现Object.assign报错,然后我试着改掉了2个使用这个函数的地方,但是发现更多的地方都在用这个,请问如何解决?
https://github.com/zloirock/core-js#ecmascript-6-object
暂时使用core-js库