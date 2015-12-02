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