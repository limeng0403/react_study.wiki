### 你懂的，一切都从Hello World开始

创建一个html页面，在body体中编写如下代码：

```
<div id="example"></div>
<script src="js/react.min.js"></script>
<script src="js/react-dom.min.js"></script>
<script src="http://cdn.bootcss.com/babel-core/5.8.23/browser.min.js"></script>
<script type="text/babel">
    ReactDOM.render(
    <h1>Hello, world!</h1>, document.getElementById('example') );
</script>
```

曾经，程序无法运行的问题在于，react好像必须要在服务器环境下运行，于是，这次，使用nodejs创建了网页运行环境。引入了expressjs框架。可以把项目下载到本地，安装nodejs之后，在项目目录下运行

```
npm install
node app.js
```

之后在浏览器中输入`localhost:3000`，就能看到页面了。如果你没有个性化hosts文件的话。


**代码说明**

大家可以看到，程序中引用了三个库：react.min.js、react-dom.min.js和browser.min.js：

+ react.min.js - React 的核心库
+ react-dom.min.js - 提供与 DOM 相关的功能
+ browser.min.js - 用于将 JSX 语法转为 JavaScript 语法

以上说明了三个库的作用。

下载地址：[https://facebook.github.io/react/](https://facebook.github.io/react/)

至于browser.min.js，因为不是react项目，所以，要找babel-core：[http://www.bootcdn.cn/babel-core/](http://www.bootcdn.cn/babel-core/)

> 注意：如果我们需要使用JSX，则`<script>`标签的type属性需要设置为text/babel。

**代码文件：study1.html**

**运行地址：localhost:3000**
