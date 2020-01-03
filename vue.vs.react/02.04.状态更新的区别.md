# 状态更新的区别
## Vue

```
<template>
	<div>
		<span>{{count}}</span>
		<button @click='btnClick' class='btn'>这是一个按钮</button>
	</div>
</template>

<script>
	export default {
         name: 'button',
         data() {
         	return {
         		count: 0,
         	}
         }
	}
	
	btnClick() {
		this.count ++ ;
	}
</script>

<style type="text/css">
	.btn {
		color: 'red';
	}
</style>
```

## React

```
import React from 'react';
// import 'btn.css';

export class Button extends React.Component {
	// constructor(props) {
    //    super(props);
    //    this.state = {
    //        count: 0,
    //    }
    // 		this.btnClick = this.btnClick.bind(this);
    // }
    
    state = {
    	count: 0,
    }

	btnClick() => {
        //  this.setState((prevState) => ({
		//     count: prevState.count + 1
		// 	}))
		this.setState({count: this.state.count ++})
	}
	
	forDom() => {
		return `<li>1<li>`;
	}

    render() {
    	let a = this.state.count;
    	a++;
        return (<div>
        	<span>{this.state.count}</span>
        	<button onClick='this.btnClick'>这是一个按钮</button>
        	<ul>
        		<li>{a}</li>
        	</ul>
        </div>)
    }
}
```

