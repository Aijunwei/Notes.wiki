# Buffer
1.大小端概念：由于在Buffer的api中有很多类似readUInt16BE，readUInt6LE的方法，分别是以大端和小端模式读取数据的，所以先要理解一下什么是大小端模式才可以理解这类方法的读写。  


大端模式，是指数据的高字节保存在内存的低地址中，而数据的低字节保存在内存的高地址中，这样的存储模式有点儿类似于把数据当作字符串顺序处理：地址由小向大增加，而数据从高位往低位放；这和我们的阅读习惯一致。  


小端模式，是指数据的高字节保存在内存的高地址中，而数据的低字节保存在内存的低地址中，这种存储模式将地址的高低和数据位权有效地结合起来，高地址部分权值高，低地址部分权值低。  
例如：0x123456  大端模式读取 0x123456 小端模式读取 0x563412  


2.Buffer 内部是按字节存储的，一个字节8位。  Uint8Array   


3.buffer不得不提的8KB   
我们实例化一个新的Buffer类，会根据实例化时的大小去申请内存空间，如果需要的空间小于8KB，则会多一次判定，判定当前的8KB载体剩余容量是否够新的buffer实例，如果够用，则将新的buffer实例保存在当前的8KB载体中，并且更新剩余的空间。  （留意内存泄露）

  
4.独享的空间
如果你想创建一个独享的空间，独立的对这块内存空间进行读写，有两种办法，1是实例化一个超过8KB长度的buffer，另外一个就是使用slowbuffer类。

5.buffer的释放
很遗憾，我们无法手动对buffer实例进行GC，只能依靠V8来进行，我们唯一能做的就是解除对buffer实例的引用。

6.清空buffer
刷掉一块buffer上的数据最快的办法是buffer.fill

# Child Process
1. child_process 模块用于在主进程中产生子进程，进而充分利用多cpu。  
2. child_process.spawn(command[, args][, options])  
`const spawn = require('child_process').spawn;`
`const ls = spawn('ls', ['-lh', '/usr']);`

`ls.stdout.on('data', (data) => {`
  `console.log(`stdout: ${data}`);`
`});`

`ls.stderr.on('data', (data) => {`
  `console.log(`stderr: ${data}`);`
`});`

`ls.on('close', (code) => {`
  `console.log(`child process exited with code ${code}`);`
`});`  
spawn无法添加回调函数。


3. child_process.exec(command[, options][, callback])  

`const exec = require('child_process').exec;`
`exec('cat *.js bad_file | wc -l', (error, stdout, stderr) => {`
  `if (error) {`
    `console.error(`exec error: ${error}`);`
    `return;`
  `}`
  `console.log(`stdout: ${stdout}`);`
  `console.log(`stderr: ${stderr}`);`
`});`  
命令和参数组合一起使用，后面可以直接添加回调函数  
4. child_process.execFile(file[, args][, options][, callback])  

5. child_process.fork(modulePath[, args][, options])  
父子进程之间建立消息通道，使用child.send进行进程间通信，监听message事件。
`const cp = require('child_process');`
`const n = cp.fork(`${__dirname}/sub.js`);`

`n.on('message', (m) => {`
  `console.log('PARENT got message:', m);`
`});`

`n.send({ hello: 'world' });`   

And then the child script, 'sub.js' might look like this:

`process.on('message', (m) => {`
  `console.log('CHILD got message:', m);`
`});`

`process.send({ foo: 'bar' });`  


