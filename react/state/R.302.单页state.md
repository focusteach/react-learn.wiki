# 官网
> 参考官方文档
* [State and Lifecycle](https://reactjs.org/docs/state-and-lifecycle.html)
* [Lifting State Up](https://reactjs.org/docs/lifting-state-up.html)


# 基本使用
## [state→view]
[参考文档](https://react.docschina.org/docs/state-and-lifecycle.html)
### 代码
```
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = {counter: 0};
  }

  render() {
    return (
      <div>
        <h2>It is {this.state.counter}.</h2>
      </div>
    );
  }
}
```
### 使用步骤
* 添加一个 class 构造函数，然后在该函数中为 this.state 赋初值：
* 把 render() 方法中的 使用 this.state.counter 
* 更新 state 使用 this.setState({counter: 'xxxx'})

## [view→state]
[参考文档](https://react.docschina.org/docs/lifting-state-up.html)
### 代码
```
class Calculator extends React.Component {
  constructor(props) {
    super(props);
    this.handleChange = this.handleChange.bind(this);
    this.state = {temperature: ''};
  }

  handleChange(e) {
    this.setState({temperature: e.target.value});
  }

  render() {
    const temperature = this.state.temperature;
    return (
      <div>
        <input
          value={temperature}
          onChange={this.handleChange} />
      </div>
    );
  }
}
```

### 步骤
* 想要onChange事件
* 在事件响应函数中调用setState


# 注意点
* 状态更新:
  > 不要直接修改 State,而是应该使用 setState(), 构造函数是唯一可以给 this.state 赋值的地方：

