### 第一阶段 React JSX

React使用JSX来替代常规的JavaScript。

JSX是一个看起来很像XML的JavaScript语法扩展。

我们不需要一定使用JSX，但它有以下优点：

+ JSX执行更快，因为它在编译为JavaScript代码后进行了优化。
+ 它是类型安全的，在编译过程中就能发现错误。
+ 使用JSX编写模板更加简单快速。

我们可以在以上代码中嵌套多个HTML标签，需要使用一个div元素包裹它，实例中的p元素添加了自定义属性data-myattribute，添加自定义属性需要使用data-前缀。

```
ReactDOM.render(
    <div>
        <h1>title</h1>
        <h2>welcome to react.</h2>
        <p data-myattribute="somevalue">this is javascript lib is nice.</p>
    </div>
    , document.getElementById('example') );
```

此段代码写在

```
<script type="text/babel"></script>
```

中。下同。

我们可以在JSX中使用JavaScript表达式。表达式写在花括号{}中。实例如下：
```
ReactDOM.render(
    <div>
        <h1>title{100+2*4}</h1>
        <h2>welcome to react.</h2>
        <p data-myattribute="somevalue">this is javascript lib is nice.</p>
    </div>
    , document.getElementById('example') );
```

在JSX中不能使用if else语句，单可以使用三元运算表达式来替代。以下实例中如果变量i等于1浏览器将输出'OK?', 如果修改i的值，则会输出'NOT BEST?'。

```
var i=1; 
ReactDOM.render(
<div>
    <h1>title{100+2*4}</h1>
    <h2>welcome to react.</h2>
    <p data-myattribute="somevalue">this is javascript lib is nice.{i = 1 ? 'OK?' : 'NOT BEST?'}</p>
</div>
, document.getElementById('example') );
```

React推荐使用内联样式。我们可以使用camelCase语法来设置内联样式。React会在指定元素数字后自动添加px。以下实例演示了为h1元素添加myStyle内联样式：

```
var i = 1; 
        
var myStyle = {
    fontSize: 48,
    color: '#FF0000'
};

ReactDOM.render(
<div>
    <h1>title{100+2*4}</h1>
    <h2 style = {myStyle}>welcome to react.</h2>
    <p data-myattribute="somevalue">this is javascript lib is nice.{i = 1 ? 'OK?' : 'NOT BEST?'}</p>
</div>
, document.getElementById('example') );
```

注释需要写在花括号中，实例如下：

```
var i = 1; 
        
var myStyle = {
    fontSize: 48,
    color: '#FF0000'
};

ReactDOM.render(
<div>
    <h1>title{100+2*4}</h1>
    {/* show detail */}
    <h2 style = {myStyle}>welcome to react.</h2>
    <p data-myattribute="somevalue">this is javascript lib is nice.{i = 1 ? 'OK?' : 'NOT BEST?'}</p>
</div>
, document.getElementById('example') );
```

JSX允许在模板中插入数组，数组会自动展开所有成员：

```
var i = 1; 
        
var myStyle = {
    fontSize: 48,
    color: '#FF0000'
};

var arr = [
        <h1>this is first of array</h1>,
        <h2>this is second of array</h2>,
    ];

ReactDOM.render(
<div>
    <h1>title{100+2*4}</h1>
    {/* show detail */}
    <h2 style = {myStyle}>welcome to react.</h2>
    {arr}
    <p data-myattribute="somevalue">this is javascript lib is nice.{i = 1 ? 'OK?' : 'NOT BEST?'}</p>
</div>
, document.getElementById('example') );
```

**代码文件：study2.html**

**运行地址：localhost:3000?name=study2**