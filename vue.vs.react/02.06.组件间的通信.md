# 组件通信	
## Vue 

### 父 -> 子
**父组件**


```
<template>
    <message-box :message="showMessage"></message-box>
</template>
<script>
    import MessageBox from './header';
    export default {
        name: 'index',
        components: {
            'message-box': MessageBox
        },
        data () {
            return {
                showMessage: '首页'
            }
        }
    }
</script>
```
**子组件prop接受**

```
<template>
    <div>
        {{msg}}
    </div>
</template>
<script>
    export default {
        name: 'message-box',
        props: {
            message: String
        },
        data () {
            return {
                msg: this.message
            }
        }
    }
</script>
```




### 子 -> 父

**父组件代码**
```
<template>
    <message-box :changeMessage="changeMessage"></message-box>
</template>
<script>
    import MessageBox from './message';
    export default {
        name: 'index',
        components: {
            'message-box': MessageBox
        },
        data () {
            return {
                showMessage: '首页'
            }
        },
        methods: {
            changeMessage () {
                this.showMessage = '分页'
            }
        }
    }
</script>
```

**子组件代码**

```
<template>
    <button @click='changeMsg'>
        {{msg}}
    </button>
</template>
<script>
    export default {
        name: 'message-box',
        data () {
            return {
                msg: '详情页'
            }
        },
        metheds: {
            changeMsg () {
                this.$emit('changeMessage');
            }
        }
    }
</script>
```

### 非父子
1. 通常采用Vuex； 
2. 不用Vuex，则可以使用空的Vue实例作为中央事件总线



## React 
### 父 -> 子
**父组件代码**

```
import React, { Component } from 'react';
import {MessageBox} from './message';

export default class PageIndex extends Component {
	constructor(props){
    	super(props)
    	this.state = {
    		showMessage: '首页'
    	}
    }
    
    render() {
    	return(
    		<div>
    			<MessageBox msg={this.state.showMessage}/>
    		</div>
    	)
    }
}
```

**子组件代码**

```
import React from 'react';

export default class MessageBox extends React.Component {
	constructor(props){
    	super(props);
    }
    
    render() {
    	return (
    		<div>{this.props.msg}</div>
    	)
    }
}
```


### 子 -> 父

**父组件代码**

```
import React, { Component } from 'react';
import {MessageBox} from './message';

export default class PageIndex extends Component {
	constructor(props){
    	super(props)
    	this.state = {
    		showMessage: '首页'
    	}
    }
    
    changeMsg(params) => {
    	this.setState({showMessage: params});
    }
    
    render() {
    	return(
    		<div>
    			<MessageBox msg={this.changeMsg}/>
    		</div>
    	)
    }
}
```

**子组件代码**

```
import React from 'react';

export default class MessageBox extends React.Component {
	constructor(props){
    	super(props);
    }
    
    change() => {
    	this.props.msg('子组件传给父组件的值');
    }
    
    render() {
    	return (
    		<button onClick='this.change'>子组件</div>
    	)
    }
}
```




