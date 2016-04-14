### 第三阶段 React State(状态)

React把组件看成是一个状态机（State Machines）。通过与用户的交互，实现不同状态，然后渲染UI，让用户界面和数据保持一致。

React里，只需更新组件的state，然后根据新的state重新渲染用户界面（不要操作 DOM）。

以下实例中创建了LikeButton组件，getInitialState方法用于定义初始状态，也就是一个对象，这个对象可以通过this.state属性读取。当用户点击组件，导致状态变化，this.setState方法就修改状态值，每次修改以后，自动调用this.render方法，再次渲染组件。

```
var LikeButton = React.createClass({
    getInitialState: function() {
        return { liked: false };
    },
    handleClick: function(event) {
        this.setState({ liked: !this.state.liked });
    },
    render: function() {
        var text = this.state.liked ? 'like' : 'not like';
        return (
            <p onClick={this.handleClick}>
                you <b>{text}</b> me.be change click me。
            </p>
        );
    }
});

ReactDOM.render(
    <LikeButton />,
    document.getElementById('example')
);
```

**代码文件：study5.html**

**运行地址：localhost:3000?name=study5**

