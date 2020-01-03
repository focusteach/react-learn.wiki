   
## 文件结构
### vue: 
单文件组件中，划分为3部分：template、script、style 。template放模板，script放 js 代码，style放css

### react: 
 js 文件和 css 文件是分开存放的

## 更新组件状态
### vue

```
this.XXX = AAA
```


### react: 需要 ，否则无法更新状态

```
this.setState({ XXX: AAA })
```



## {{ }} <----> {  }
### vue: 中想在html里插入 内容需要用 双大括号          

```
<template>
      <div>
         {{ msg }}
     </div>
 </div>
```



### 在react 中则用 { } 一个大括号  

```
return (<div>{this.state.msg}</div>)
```

## v-bind(:) <----> {  }
### 在vue中，要绑定属性、绑定prop的话需要用 v-bind (缩写是 ： 一个冒号)   

```
<img :src="url" />
```
```
<img v-bind:src="url" />
```
### 在react中 还是使用 {  }   

```
<img src={this.state.url} />   
```

## v-on(@) <----> onChange...
### 在vue中，要绑定事件要用 v-bind （缩写 @）。例如点击事件

```
<button v-on:click="onClick">click</button>
```

```
<button @click="onClick">click</button>
```

### react里则使用类似dom里的事件名，但为驼峰写法。例如 onChange 
<button onChange={this.onClick.bind(this)}>click</button>


## v-model <----> onChange 和 value  
### vue: v-model 直接实现了双向绑定               

```
<input v-model="username"/>
```
### react: 因为是单向数据流，所以需要自己实现双向绑定 

```
<input value={this.state.username} 
       onChange={this.handleInput.bind(this)}/>
```

```
handeleInput = (value)=> {
    this.setState({username:value});
}
```


## v-for  <----> map
###   vue: v-for 实现循环

```
<div v-for="item in items">
   <h1>item.title</h1>
   <img :src="item.url">
</div>
```

### react : 可以用 map实现
```
{
    this.state.items.map(item=>(
      <div v-for="item in items">
           <h1>item.title</h1>
           <img :src="item.url">
        </div>  
    ))
}
```

## Ref
Vue和React中获取ref的方式是相同的，但是获取到的ref和写法有些许差异。
Vue | React
---|---
this.$refs.example | this.refs.example


	
	