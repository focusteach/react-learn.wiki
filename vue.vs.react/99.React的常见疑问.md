React的常见疑问：

1. constructor（）是ES6写法所特有的（代替了ES5的 getDefaultProps(){} ,getInitialState(){}）到底要不要写?
```
答: 如果你需要设置默认的状态就要写
```


2. super( ) 要不要传 props ?

```
答: constructor () 必须配上 super(), 
如果要在constructor 内部使用 this.props 就要 传入props , 否则不用
```


3. 绑定事件到底要不要在构造函数constructor（）中进行？

```
答: JS 的bind 每次都会返回一个新的函数, 为了性能等考虑, 要在constructor中绑定事件
```


4. 什么情况下在constructor（）中初始化事件 和 初始化状态?

```
比如: input 需要一个默认value的时候, 你就要 初始化状态了
```
