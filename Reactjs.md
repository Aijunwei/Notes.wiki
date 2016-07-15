# state暂时不支持使用Immutable；  
但是state里某一项的value值支持：  
否则在setState后会转化为plain object：https://github.com/facebook/react/issues/3303  
### 开发过程中发现Object.assign报错,然后我试着改掉了2个使用这个函数的地方,但是发现更多的地方都在用这个,请问如何解决?
https://github.com/zloirock/core-js#ecmascript-6-object
暂时使用core-js库  
### react事件解耦 提升性能  
在使用事件绑定，如<Component onClick={this.listener.bind(this)} /> 会导致每次onClick的引用都不一样，相当于props改变了，导致不需要的re-render，解决方案，不在组件中bind(this),在构造函数中保存引用，this.listener=this.listener.bind(this);另一种方式使用EventEmitter3库，用EventEmitter来做事件相关的，不给组件添加onClick类的事件类型的props，而且能够将组件解耦。（需要把EventEmitter当做属性传递到子组件中，用于触发事件，相当于子组件触发父组件的listener）https://github.com/primus/eventemitter3