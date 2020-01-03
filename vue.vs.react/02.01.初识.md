# 初识
## 相同之处

两者均采用虚拟Dom（virtual Dom）- 用Js模拟DOM结构，DOM变化的对比，放在Js层，以提高重绘性能

## 不同之处
React | Vue
---|---
单向数据绑定(props -> state) | 双向数据绑定(如: v-model)
更强调数据的不可变	 | 基于是数据可变的
.JSX; .JS ; .TSX     |	.Vue
类式的写法，API很少	 | 声明式的写法(结合TS更复杂)