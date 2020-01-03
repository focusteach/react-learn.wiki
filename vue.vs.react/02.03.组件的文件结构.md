


# 实现一个按钮组件
## vue
### Button.vue

```
<template>
	<button @click='btnClick' class='btn'>这是一个按钮</button>
</template>

<script>
	export default {
         name: 'button',
	}
	
	btnClick() {
		doSomething;
	}
</script>

<style type="text/css">
	.btn {
		color: 'red';
	}
</style>
```


## react
### 1. Button.jsx

```
import React from 'react';
import 'btn.css';

export default class Button extends React.Component {
	btnClick() => {
		doSomething;
	}

    render() {
        return <button onClick='btnClick' className='btn'>这是一个按钮</button>
    }
}
```

### 2. btn.css

```
.btn {
	color: 'red';
}
```


