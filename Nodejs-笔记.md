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

# Cluster  用于管理多个nodejs进程   
cluster是一个nodejs内置的模块，用于nodejs多核处理。cluster模块，可以帮助我们简化多进程并行化程序的开发难度，轻松构建一个用于负载均衡的集群。   
1.Node.js给我们提供了cluster模块，它可以生成多个工作线程来共享同一个TCP连接。  
首先，Cluster会创建一个master，然后根据你指定的数量复制出多个server app（也被称之为工作线程）。它通过IPC通道与工作线程之间进行通信，并使用内置的负载均衡来更好地处理线程之间的压力，该负载均衡使用了Round-robin算法（也被称之为循环算法）。  
当使用Round-robin调度策略时，master accepts()所有传入的连接请求，然后将相应的TCP请求处理发送给选中的工作线程（该方式仍然通过IPC来进行通信）。  
_cluster的工作原理_
每个worker进程通过使用child_process.fork()函数，基于IPC（Inter-Process Communication，进程间通信），实现与master进程间通信。  

当worker使用server.listen（...）函数时 ，将参数序列传递给master进程。如果master进程已经匹配workers，会将传递句柄给工人。如果master没有匹配好worker，那么会创建一个worker，再传递并句柄传递给worker。

`var cluster = require('cluster');  `
`var http    = require('http');  `
`var os      = require('os');`

`var numCPUs = os.cpus().length;`

`if (cluster.isMaster) {  `
  `// Master:`
  `// Let's fork as many workers as you have CPU cores`

  `for (var i = 0; i < numCPUs; ++i) {`
    `cluster.fork();`
  `}`
`} else {`
  `// Worker:`
  `// Let's spawn a HTTP server`
  `// (Workers can share any TCP connection.`
  `//  In this case its a HTTP server)`

  `http.createServer(function(req, res) {`
    `res.writeHead(200);`
    `res.end("hello world");`
  `}).listen(8080);`
`}`
2. 使用PM2的方式  
PM2内部包含了所有上述的处理逻辑，因此你不必对代码做任何修改。我们将上面的代码还原成最原始的形式：  
`var http = require('http');`

`http.createServer(function(req, res) {  `
  `res.writeHead(200);`
  `res.end("hello world");`
`}).listen(8080);`  
然后在控制台执行：  

$ pm2 start app.js -i 4  

　-i <number of workers>参数用来告诉PM2以cluster_mode的形式运行你的app（对应的叫fork_mode），后面的数字表示要启动的工作线程的数量。如果给定的数字为0，PM2则会根据你CPU核心的数量来生成对应的工作线程。  

不论什么情况下，保持你的apps一直运行  
　　如果任意一个工作线程挂掉了，不用担心，PM2会立即将其重启  

# Worker 相当于一个process  
1. Event :disconnect,error,exit,listening,message,online,
2. worker.disconnect()
In a worker, this function will close all servers, wait for the 'close' event on those servers, and then disconnect the IPC channel. 
3. worker.exitedAfterDisconnect 
在调用kill或者disconnect方法后才存在。 
4. cluster事件  disconnect exit fork listening message（在worker的message之前调用） online

_exit_用于重启进程


`cluster.on('exit', (worker, code, signal) => {`
  `console.log('worker %d died (%s). restarting...',`
    `worker.process.pid, signal || code);`
  `cluster.fork();`
`});`

5. cluster.disconnect([callback])  
在每一个worker中调用响应的disconnect方法，温和的杀死主进程  


6. cluster.fork 用于生成一个进程，worker  


7.cluster.worker  当前worker
 



