### 第四阶段 React Props

state和props主要的区别在于props是不可变的，而state可以根据与用户交互来改变。这就是为什么有些容器组件需要定义state来更新和修改数据。 而子组件只能通过state来传递数据。

你可以通过getDefaultProps()方法为props设置默认值，实例如下：

```
var HelloMessage = React.createClass({
    getDefaultProps: function() {
        return {
            name: 'Runoob'
        };
    },
    render: function() {
        return <h1>Hello {this.props.name}</h1>;
    }
});

ReactDOM.render(
    <HelloMessage />,
    document.getElementById('example')
);
```

**代码文件：study6.js**

**运行地址：localhost:3000?name=study6**

以下实例演示了如何在应用中组合使用state和props。我们可以在父组件中设置state， 并通过在子组件上使用props将其传递到子组件上。在render函数中, 我们设置name和site来获取父组件传递过来的数据。

```
var WebSite = React.createClass({
    getInitialState: function() {
        return {
            name: "菜鸟教程",
            site: "http://www.runoob.com"
        };
    },

    render: function() {
        return (
            <div>
                <Name name={this.state.name} />
                <Link site={this.state.site} />
            </div>
        );
    }
});

var Name = React.createClass({
    render: function() {
        return (
            <h1>{this.props.name}</h1>
        );
    }
});

var Link = React.createClass({
    render: function() {
        return (
            <a href={this.props.site}>
                {this.props.site}
            </a>
        );
    }
});

ReactDOM.render(
    <WebSite />,
    document.getElementById('example')
);
```

**代码文件：study7.js**

**运行地址：localhost:3000?name=study7**

Props验证使用propTypes，它可以保证我们的应用组件被正确使用，React.PropTypes提供很多验证器 (validator) 来验证传入数据是否有效。当向props传入无效数据时，JavaScript控制台会抛出警告。
以下实例创建一个Mytitle组件，属性title是必须的且是字符串，如果是一个数字则会报错：

```
var title = "Study";
// var title = 123;
var MyTitle = React.createClass({
    propTypes: {
        title: React.PropTypes.string.isRequired,
    },

    render: function() {
        return <h1> {this.props.title} </h1>;
    }
});
ReactDOM.render(
    <MyTitle title={title} />,
    document.getElementById('example')
);
```

如果title使用数字变量，控制台会出现以下错误信息：

Warning: Failed propType: Invalid prop `title` of type `number` supplied to `MyTitle`, expected `string`.

更多验证器说明如下：

```
React.createClass({
    propTypes: {
        // 可以声明 prop 为指定的 JS 基本数据类型，默认情况，这些数据是可选的
        optionalArray: React.PropTypes.array,
        optionalBool: React.PropTypes.bool,
        optionalFunc: React.PropTypes.func,
        optionalNumber: React.PropTypes.number,
        optionalObject: React.PropTypes.object,
        optionalString: React.PropTypes.string,

        // 可以被渲染的对象 numbers, strings, elements 或 array
        optionalNode: React.PropTypes.node,

        //  React 元素
        optionalElement: React.PropTypes.element,

        // 用 JS 的 instanceof 操作符声明 prop 为类的实例。
        optionalMessage: React.PropTypes.instanceOf(Message),

        // 用 enum 来限制 prop 只接受指定的值。
        optionalEnum: React.PropTypes.oneOf(['News', 'Photos']),

        // 可以是多个对象类型中的一个
        optionalUnion: React.PropTypes.oneOfType([
            React.PropTypes.string,
            React.PropTypes.number,
            React.PropTypes.instanceOf(Message)
        ]),

        // 指定类型组成的数组
        optionalArrayOf: React.PropTypes.arrayOf(React.PropTypes.number),

        // 指定类型的属性构成的对象
        optionalObjectOf: React.PropTypes.objectOf(React.PropTypes.number),

        // 特定 shape 参数的对象
        optionalObjectWithShape: React.PropTypes.shape({
            color: React.PropTypes.string,
            fontSize: React.PropTypes.number
        }),

        // 任意类型加上 `isRequired` 来使 prop 不可空。
        requiredFunc: React.PropTypes.func.isRequired,

        // 不可空的任意类型
        requiredAny: React.PropTypes.any.isRequired,

        // 自定义验证器。如果验证失败需要返回一个 Error 对象。不要直接使用 `console.warn` 或抛异常，因为这样 `oneOfType` 会失效。
        customProp: function(props, propName, componentName) {
            if (!/matchme/.test(props[propName])) {
                return new Error('Validation failed!');
            }
        }
    },
    /* ... */
});
```

