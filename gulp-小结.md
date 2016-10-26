# gulp-data  
Generate a data object from a variety of sources: json, front-matter, databases, promises, anything... and set it to the file object for other plugins to consume.
从json，数据库，promise等任何资源中生成一个对象，提供给其他插件。  
这一个插件是我在使用ejs模板的时候偶然发现的。当时我正苦恼于如何将数据打入到ejs中，以便我通过gulp创造出属于我的html。它绝对是一个利器。
gulp-ejs,gulp-swig,gulp-jade可以获取gulp-data 返回的Object作为入参   
`gulp.task('ejs', function(){`
   `return gulp.src(tplDir + '/**/*.html')`
        `.pipe(data(function (file) { `
            `var filePath = file.path;`
            `//新闻详细页`
            `if(/\\news\\/.test(filePath)){`
              `//  distDir='./dest/news';`
                `return Object.assign(JSON.parse(fs.readFileSync(tplDir + '/global.json')), {`
                `local: JSON.parse(fs.readFileSync( path.join(path.dirname(filePath),'newsItem.json')))`
                `}); `
            `}`
            `// global.json 全局数据，页面中直接通过属性名调用`
            `return Object.assign(JSON.parse(fs.readFileSync(tplDir + '/global.json')), {`
                `// local: 每个页面对应的数据，页面中通过 local.属性 调用`
                `local: JSON.parse(fs.readFileSync( path.join(path.dirname(filePath), path.basename(filePath, '.html') + '.json')))`
            `}) `
        `}))`
        `.pipe(ejs().on('error', function(err) {`
            `gutil.log(err);`
            `this.emit('end');`
        `}))`
        `.pipe(gulp.dest(distDir));`
`});`
#  gulp-imagemin 压缩图片  
Minify PNG, JPEG, GIF and SVG images with imagemin  
`const gulp = require('gulp');`
`const imagemin = require('gulp-imagemin');`

`gulp.task('default', () =>`
    `gulp.src('src/images/*')`
        `.pipe(imagemin())`
        `.pipe(gulp.dest('dist/images'))`
`);`


# imagemin-pngquant 无损压缩png   
//压缩图片
`gulp.task('imagemin',['clean:img'],function () {`
    `return gulp.src('./dest/images/*.*')`
     `.pipe(cache(imagemin({`
        `progressive: true, //无损压缩jpg,  svgoPlugins:[{removeViewBox: false}]`
        `use: [pngquant()] //使用pngquant深度压缩png图片`
     `})))`
     `.pipe(rev())`
     `.pipe(gulp.dest(productDir+'/images'))`
     `.pipe(rev.manifest())`
     `.pipe(gulp.dest(productDir+'/images'));`
`});`

#  gulp-cache 缓存文件，配合其他任务，不需要每次操作都对所有文件执行，如图片压缩任务
This keeps an in-memory cache of files (and their contents) that have passed through it. If a file has already passed through on the last run it will not be passed downstream. This means you only process what you need and save time + resources.

#  gulp-rev  文件加md5  
[gulp-fev](https://github.com/sindresorhus/gulp-rev)
可以为文件生成md5戳，并且生成响应的rev-manifest.json文件，可结合gulp-rev-replace对相应的文件进行替换，解决静态文件缓存问题。
`const gulp = require('gulp');`
`const rev = require('gulp-rev');`

`gulp.task('default', () =>`
    `// by default, gulp would pick `assets/css` as the base,`
    `// so we need to set it explicitly:`
    `gulp.src(['assets/css/*.css', 'assets/js/*.js'], {base: 'assets'})`
        `.pipe(gulp.dest('build/assets'))  // copy original assets to build dir`
        `.pipe(rev())`
        `.pipe(gulp.dest('build/assets'))  // write rev'd assets to build dir`
        `.pipe(rev.manifest())`
        `.pipe(gulp.dest('build/assets'))  // write manifest to build dir`
`);`
`An asset manifest, mapping the original paths to the revisioned paths, will be written to build/assets/rev-manifest.json:`

`{`
    `"css/unicorn.css": "css/unicorn-d41d8cd98f.css",`
    `"js/unicorn.js": "js/unicorn-273c2cin3f.js"`
`}`
#  为图片添加md5并且替换css和html的图片
1. gulp-rev 图片添加md5，并且生成rec-manifest.json；
2. gulp-rev-replace插件进行替换文件名字

var rev = require('gulp-rev'); //文件名加md5后缀
`gulp.task('imagemin',['clean:img'],function () {`
    `return gulp.src('./dest/images/*.*')`
     `.pipe(cache(imagemin({`
        `progressive: true, //无损压缩jpg,  svgoPlugins:[{removeViewBox: false}]`
        `use: [pngquant()] //使用pngquant深度压缩png图片`
     `})))`
     `.pipe(rev())`
     `.pipe(gulp.dest(productDir+'/images'))`
     `.pipe(rev.manifest())`
     `.pipe(gulp.dest(productDir+'/images'));`
`});`
//替换css中的图片名字
`gulp.task('replaceCSSImageName',function(){`
    `var manifest = gulp.src(productDir+"/images/rev-manifest.json"),`
        `cssDir=productDir+"/css/*.css";`
    `return gulp.src([cssDir])`
        `.pipe(revReplace({manifest:manifest}))`
        `.pipe(gulp.dest(productDir+"/css"));`
`});`
# gulp-htmlmin 压缩html   


# gulp-rev-collector 替换md5 js，css
We can use gulp-rev to cache-bust several assets and generate manifest files for them. Then using gulp-rev-collector we can collect data from several manifest files and replace links to assets in html templates.  
结合gulp-rev生成的rev-manifiest.json文件来替换html文件中的css和js文件为带md5戳的新文件，解决缓存问题。
`//revreplace替换MD5串的文件（js,css）,压缩html`
`gulp.task('rev',function(){`
   `return gulp.src(['product/**/*.json','dest/**/*.html','dest/*.html'])`
          `.pipe(revCollector({replaceReved: true}))`
          `.pipe(minifyHTML({collapseWhitespace: true}))`
          `.pipe(gulp.dest('./product'));`
`});`


# gulp-uglify压缩js
//压缩js (md5)
`gulp.task('minifyjs',['clean:js'],function() {`
    `return gulp.src('dest/js/*.js')`
        `//.pipe(gulp.dest(productDir+'/js'))    //输出main.js到文件夹`
        `//.pipe(rename({suffix: '.min'}))   //rename压缩后的文件名`
        `.pipe(uglify())    //压缩`
        `.pipe(rev())`
        `.pipe(gulp.dest(productDir+'/js'))//输出`
        `.pipe(rev.manifest())`
        `.pipe(gulp.dest(productDir+'/js'));  `
`});`

# gulp-ruby-sass 编译scss成css
`gulp.task('scssify', function () {`
    `return sass('dest/css/*.scss').pipe(gulp.dest('dest/css'));`
`});`

# gulp-minify-css 压缩css  推荐使用gulp-clean-css
`var minifycss= require('gulp-minify-css');`
`pipe(minifycss())`


`var gulp = require('gulp');`
`var cleanCSS = require('gulp-clean-css');`

`gulp.task('minify-css', function() {`
  `return gulp.src('styles/*.css')`
    `.pipe(cleanCSS({compatibility: 'ie8'}))`
    `.pipe(gulp.dest('dist'));`
`});`

# gulp-clean 用于删除目录  
清空css目录下文件  
`gulp.task('clean:css',function(){`
    `return gulp.src(productDir+'/css').pipe(clean());`
`});`

# copy 
``gulp.src(".files").pipe(gulp.dest(targetDir))``

# run-sequence 按顺序执行gulp-task（注意：每个task要return，才能确保按顺序）
`gulp.task('production',function(callback){`
    `return runSequence('scssify',['minifycss','minifyjs','imagemin'],['copy:js','copy:pdf','rev'],'replaceCSSImageName','replaceHtmlImageName',callback);`

`});`

***

#browser-sync  
用于开发环境下浏览器自动重载，在代码改变后能够自动刷新浏览器。  
// 静态服务器
`var gulp        = require('gulp');`
`var browserSync = require('browser-sync')`
`````````gulp.task('browser-sync', function() {`````````
    `````````browserSync.init({`````````
        `````````server: {`````````
            `````````baseDir: "./"`````````
        `````````}`````````
    `````````});`````````
`````````});`````````
参考链接 http://www.browsersync.cn/docs/gulp/
browserSync.reload
// 静态服务器 + 监听 scss/html 文件
`gulp.task('serve', ['sass'], function() {`

    `browserSync.init({`
        `server: "./app"`
    `});`

    `gulp.watch("app/scss/*.scss", ['sass']);`
    `gulp.watch("app/*.html").on('change', reload);`
`});`

`// scss编译后的css将注入到浏览器里实现更新`
`gulp.task('sass', function() {`
    `return gulp.src("app/scss/*.scss")`
        `.pipe(sass())`
        `.pipe(gulp.dest("app/css"))`
        `.pipe(reload({stream: true}));`
`});`
有时候，您可能只是想完全重新加载页面 (例如，处理一堆JS文件后), 但您希望在任务发生后重载。这将在 gulp 4.x.x 时变得更容易, 但现在您可以做到以下几点： (确保您 return 从您的工作流 ，以确保 browserSync.reload() 被调用在正确的时间。  
// 处理完JS文件后返回流
`gulp.task('js', function () {`
    `return gulp.src('js/*js')`
        `.pipe(browserify())`
        `.pipe(uglify())`
        `.pipe(gulp.dest('dist/js'));`
`});`

`// 创建一个任务确保JS任务完成之前能够继续响应`
`// 浏览器重载`
`gulp.task('js-watch', ['js'], browserSync.reload);`

`// 使用默认任务启动Browsersync，监听JS文件`
`gulp.task('serve', ['js'], function () {`

    `// 从这个项目的根目录启动服务器`
    `browserSync({`
        `server: {`
            `baseDir: "./"`
        `}`
    `});`

    `// 添加 browserSync.reload 到任务队列里`
    `// 所有的浏览器重载后任务完成。`
    `gulp.watch("js/*.js", ['js-watch']);`
`});`

***


