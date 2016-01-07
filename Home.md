Welcome to the Notes wiki!
#  Webpack
_Webpack 是德国开发者 Tobias Koppers 开发的模块加载器Instagram 工程师认为这个方案很棒, 似乎还把作者招过去了在 Webpack 当中, 所有的资源都被当作是模块, js, css, 图片等等..因此, Webpack 当中 js 可以引用 css, css 中可以嵌入图片 dataUrl，对应各种不同文件类型的资源,_
## invoke webpack
进入到含webpack.config.js的目录
* webpack for building once for development
* webpack -p for building once for production (minification)
* webpack --watch for continuous incremental build in development (fast!)
* webpack -d to include source maps

## Compile-to-JS languages
npm install babel-loader coffee-loader

简单配置文件

`// webpack.config.js`
`module.exports = {`
  `entry: './main.js',`
  `output: {`
    `filename: 'bundle.js'       `
  `},`
  `module: {`
    `loaders: [`
      `{ test: /\.coffee$/, loader: 'coffee-loader' },`
      `{ test: /\.js$/, loader: 'babel-loader' }`
    `]`
  `}`
`};`

加入如下模块，在使用require时可以不加后缀

 resolve: {
    // you can now require('file') instead of require('file.coffee')
    extensions: ['', '.js', '.json', '.coffee'] 
  }
https://github.com/petehunt/webpack-howto
## Stylesheets and images
`require('./bootstrap.css');`
`require('./myapp.less');`

`var img = document.createElement('img');`
`img.src = require('./glyph.png');`

module.exports = {

  entry: './main.js',

  output: {

    path: './build', // This is where images AND js will go

    publicPath: 'http://mycdn.com/', // This is used to generate URLs to e.g. images

    filename: 'bundle.js'

  },

  module: {

    loaders: [

      { test: /\.less$/, loader: 'style-loader!css-loader!less-loader' }, // use ! to chain loaders

      { test: /\.css$/, loader: 'style-loader!css-loader' },

      {test: /\.(png|jpg)$/, loader: 'url-loader?limit=8192'} // inline base64 URLs for <=8k images, direct URLs for the rest

    ]

  }

};

## 多个入口
`// webpack.config.js    `    
  `module.exports = {    `    
  `entry: {    `    
    `Profile: './profile.js',    `    
    `Feed: './feed.js'     `    
  `},     `    
  `output: {   `    
    `path: 'build',    `    
    `filename: '[name].js' // Template based on keys in entry above    `       
  `}     `         
`};  `     

# Webpack 配置文件
 require('path');   
Nodejs的Path对象，用于处理目录的对象。  
**比较实用的方法：**   
1. path.normalize(p) 格式化路径   
示例：  
`path.normalize('/foo/bar//baz/asdf/quux/..');`  
`=> '/foo/bar/baz/asdf'`  

2. path.join([path1],[path2],[...]) 路径合并 （将所有名称用path.seq串联起来，然后用normailze格式化） 
示例：  
1
2
` path.join('///foo', 'bar', '//baz/asdf', 'quux', '..');`  
`=>'/foo/bar/baz/asdf'`  
 
3. path.resolve([from...],to) 路径寻航，相当于不断的调用cd命令到指定目录  

4. path.relative(from,to) 相对路径 返回某个路径下，另一个路径的相对位置串  

示例：  
` path.relative('C:\\orandea\\test\\aaa', 'C:\\orandea\\impl\\bbb')`  
`=>'..\\..\\impl\\bbb'`  
 
`path.relative('/data/orandea/test/aaa', '/data/orandea/impl/bbb')`  
`=>'../../impl/bbb'`  

5. path.dirname(p) 返回目录名字  
示例：  
path.dirname('/foo/bar/baz/asdf/quux')  
=>'/foo/bar/baz/asdf'  

6. path.basename(p, [ext]) 文件名称
 特点：返回指定的文件名，返回结果可排除[ext]后缀字符串

## __dirname:
在任何模块文件内部，可以使用__dirname变量获取当前模块文件所在目录的完整绝对路径  

## output option是个对象类型的值，option下的每个属性都可能会影响webpack模块打包结果  

1. output.path：字符串类型的值，指定webpack的输出文件路径

2. output.filename: 字符串类型，指定模块集生成的文件名字，在path路径下：  
例：'dist/js/[name].js'

可以使用如下变量:   

1）[name]:模块集的名字，即entry中的key。  
2）[hash]:编译的hash值，和模块集的代码有关，hash在代码改变时会随之改变，用于生成环境下解决客户端缓存的问题。  
3）[chunkhash]:模块集名称的hash值，不可以与[hash]同时使用。  

3.output.chunkFilename: 用于指定非程序入口模块集的文件名称   
可以使用如下变量：  

1) [id]: 代表模块集的id

2) [name]: 代表模块集的名称，和require.ensure的第三个参数 

3) [hash]: 代表编译hash值，与模块集的代码有关，如果模块集的代码有修改，hash值也会变，这个在生成环境里可以解决客户端的缓存问题  

4) [chunkhash]: 代表模块集名称的hash值，注意chunkhash与hash不能同时使用  

4.output.publicPath: 用来生成url，指定域名；output.publicPath指定webpack模块打包后在服务器的路径  

5.externals: 不需要经过webpack处理的第三方库，但是会成为生成的模块（bundle.js）的依赖  

# Webpack and Compass
http://www.checkme.tw/wordpress/react-webpack-generator/  
http://browniefed.com/blog/2014/12/24/webpack-and-compass/  

`{`  
  `test   : /.scss$/,`  
  `loader : ExtractTextPlugin.extract(`  
     `'style-loader', `  
     `'css-loader!sass-loader?includePaths[]=' `  
      `+ path.resolve(__dirname, './node_modules/compass-mixins/lib')`  
  `)`  
`}`  
