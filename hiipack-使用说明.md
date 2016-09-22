## hiipack

hiipack是一个基于webpack的前端开发工具，具有本地服务、打包、压缩、调试、代码上传的功能，同时本地开发服务支持多个工程。

### 安装

    npm install -g hiipack

如果要使用最新版本（可能不稳定），可以选择从github直接安装: 
   
    npm install -g https://github.com/zdying/hiipack#branch-name

注意替换`branch-name`

### 使用帮助

`hiipack`安装完成后，系统中会增加`hiipack`命令和`hii`命令，两个一样，后者更简短。可以执行`hiipack`或者`hii`, 如果能看到版本号和邮箱信息，表示安装成功。

`hii -h`或者`hii --help`可以查看帮助信息。

### 如何开始

#### 初始化一个工程 - `hii init <project-name>`

**`hii init project-name`**会默认初始化一个项目模板，可以通过参数`-t`或者`--type`指定项目类型，可选值：

* `empty`: 空项目
* `es6`: 使用ECMAScript 2015的项目
* `react`: 使用`react`的项目
* `react-redux`: 使用`react`和`redux`的项目
* `normal`: 普通项目， **默认为`normal`**
* `vue`: Vue.js项目(**hiipack本身不支持vue模板编译，但是简单配置就可以了**)

#### 启动本地服务 - `hii start`

假设项目目录为`/Users/user-name/workspace/todo`, 初始化`todo`后，进入到**上一级目录**`/Users/user-name/workspace/`, 执行：

    `hii start`

默认端口是`8800`, 如果要自己指定端口，可以使用参数`-p <port>`或者`--port <port>`, 比如:

    `hii start -p 9876`

如果要打开浏览器，可以使用参数`-o`或者`--open`, 比如:

    `hii start -p 9876 -o`

默认情况下只显示`access`和`info`日志，不会显示调试信息，如果要现实可以使用参数`-d`或者`--debug`, 比如:

   `hii start -p 9876 -o -d`

#### 打包代码 - `hii pack`

打包的代码，会根据配置文件，把文件打包到一起，但是不压缩混淆代码，打包的文件会添加版本号`@dev`。

打包后的代码位于**`project/dev/`**中。

#### 打包压缩代码 - `hii min`

构建线上环境的代码，代码会被打包到一起并且压缩，添加版本号`@md5_hash`。

打包后的代码位于**`project/prd/`**中。

#### 上传代码到远程服务器 - `hii sync`

把当前目录的代码上传到服务器，要上传的内容和服务器用户、IP、目录等配置，在项目根目录的`dev.json`中, 配置例子: 

```json
{
  "source": "./",
  "server": "192.168.100.200",
  "path": "/path/to/your/project/",
  "exclude": [".git", ".DS_Store", "node_modules", "prd", "loc", "dll"]
}
```

#### 启动代理服务

如果要使用代理服务功能， 启动时添加参数`--proxy`, 默认端口为`4936`(4 * 9 = 36 :))。

启动代理服务后，hiipack回去解析功能里面的`rewrite`文件，根据里面的配置规则转发请求。

### 项目配置文件

配置文件为项目根目录的`hii.config.js`,`hii.config.development.js`,`hii.config.beta.js`,`hii.config.production.js`。
第一个为-`基本配置文件`，后面为不同环境（*开发环境*/*beta测试环境*/*生产环境*)对应的配置文件－`环境配置文件`，`环境配置文件`会跟`基本配置文件`合并, **`环境配置文件`中的字段直接覆盖`基本配置文件`中的字段**。

* `hii.config.js`: 基本配置文件
* `hii.config.development.js`: 本地开发环境采用的配置，`hii start`启动服务后使用
* `hii.config.beta.js`: 打包beta环境代码采用的配置，`hii pack`时使用
* `hii.config.production.js`: 打包prod环境代码采用的配置，`hii min`时使用

### 配置字段

配置字段分为三类: 

* `内置配置`: `hiipack`内置的一些配置
* `基础配置`: `webpack`所需要的一些配置
* `扩展配置`: 需要扩展的一些配置，这些配置字段不覆盖`内置配置`，而是合并（**只有对象或者数组类型的配置才合并，其他基本类型字段还是覆盖**
* `自定义配置`: 用户自定义插件或者其他的一些配置

#### 基础配置

基本配置包括: 

* `library`: 需要单独打包的模块, 这些模块打包到单独的模块, 便于浏览器缓存
* `babel`: `babel`相关配置
* `entry`: 具体的业务代码入口文件
* `alias`: 模块目录别名，可以简化模块引入的路径，避免复杂的相对路径
* `statics`: 静态文件，静态文件不会被处理，直接复制到编译后的目录中
* `autotest`: 自动化测试相关配置(这里配置的依赖也不需要自己安装，hiipack会自动安装), 目前只支持`mocha`

具体使用例子：

```javascript
// hii.config.js
module.exports = {
    /**
     * 需要单独打包的第三方库
     * 例如: {lib: ['react', 'react-dom']}
     * 会把'react'和'react-dom'打包到lib.js
     */
    library: {
        lib: ['react', 'react-dom', 'redux', 'react-redux', 'react-cookie']
    },
    /**
     * 配置babel相关东西
     */
    babel: {
        plugins: null,
        presets: ['babel-preset-react', 'babel-preset-es2015-loose'],
        include: null,
        exclude: null
    }
    /**
     * 业务代码入口
     */
    entry: {
        home : "src/home/index",
        detail : "src/detail/index"
    },
    /**
     * 别名, 避免在代码中出现很长的相对路径
     */
    alias: {
        'root': 'src',
        'list': 'src/list',
        'lib': 'src/lib',
        'detail': 'src/detail'
    },
    /**
     * 不需要处理的静态文件, 直接复制, statics可以是数组，
     * 下面的配置会把`src/static`下面的所有文件，直接复制到： `最终编译后根目录/static`下面
     */
    statics: {
        from: 'src/static',
        to: 'static'
    }
    /**
     * 数组
     */
    /* statics: [
         {
            from: 'src/static',
            to: 'static'
         },
         {
            from: 'src/static1',
            to: 'static1'
         }
    ] */,
    /**
     * 自动化测试框架配置
     */
    autoTest: {
        framework: 'mocha',
        // assertion: 'expect'
        assertion: ['expect', 'assert']
    }
};
```

#### 扩展配置

除了上面的基本配置之外，`hiipack`还支持一些额外的配置来实现一些其他的特性，比如`loaders`可以添加处理其他类型文件的能力，而不需要更新`hiipack`本身。

一个具体的场景：`hiipack`默认不支持`mustache`模板的编译，而我们要在项目中使用`mustache`, 我们可以自己配置`mustache-loader`来支持，**而且我们不需要在前端项目中安装`mustache-loader`, 也不需要更新`hiipack`**, 只要配置了`loaders`, `hiipack`内部会自动安装相应的内容。

更多配置包括:

* `loaders`: 项目需要使用的额外的`loader`(loader相关的内容可以查看[webpack的文档](https://webpack.github.io/docs/loaders.html))，这些`loader`不在`hiipack`原生支持的范围之内。**原生支持的不需要在这里配置**。

* `其他`: 其他的`plugin`或者`loader`需要的配置，直接写到`hii.config.js`中

具体使用例子:

```javascript
// hii.config.js
module.exports = {
    //...
    extend: {
        module: {
            loaders: [{
                test: /\.(mustache|html)$/,
                loader: 'mustache'
            },
            {
                'markdown-loader': function(markdownLoader, markdownLoaderPath) {
                    return {
                        test: /\.(markdown|md)$/,
                        loader: 'html!markdown'
                    }
                }
                'other-loader': {
                    test: /\.md$/,
                    loader: 'html!ohter'
                }
            }]
        },
        plugins: [

        function() {
            console.log('custom plugin 1');
        },
        {
            'date-format': function(dateFormat, pkgPath) {
                console.log('callback2: data-format,', dateFormat, pkgPath);
                return function() {
                    console.log('custom plugin 2, date =>', dateFormat('yyyy-MM/dd hh||mm//ss.SSS', new Date()));
                }
            },
            'underscore float-math': function(_, math, _path, mathPath) {
                console.log('callback3: data-utils,', _, math, _path, mathPath);
                return function() {
                    console.log('custom plugin 3', 0.3 - 0.2, math.sub(0.3, 0.2), _.isEmpty([1, 2, 3]), _path, mathPath);
                }
            }
        }],
    },
    vue: {
        loaders: {
            js: 'babel-loader?presets[]=' + __hiipack__.resolve('babel-preset-es2015-loose') + '&plugins[]=' + __hiipack__.resolve('babel-plugin-transform-runtime') + '&comments=false'
        }
    }
}
```