# 总结一

- 定位

```
position:定位：相对定位(absolute)，绝对定位(relative)  默认情况下使用的是相对定位
top:上
bottom:下
left:左
right:右
```

- 图像变换

```
scaleX :水平方向缩放
scaleY :垂直方向缩放
rotation :旋转
translateX :水平方向平移
translateY :水平方向平移
```

- 阴影

```
shadowColor
shadowOffset
shadowOpacity
shadowRadius
```

- 图片相关属性

```
resizeMode:enum('cover','contain','stretch') contain 是指无论如何图片都包含在指定区域内，假设设置的宽度高度比图片大，则图片居中显示，否则，图片等比缩小显示
overflow:enum('visible','hidden')
tintColor:着色，rgb 字符串类型
opacity:透明度
```

- 字体相关属性

```
color:字体颜色
fontFamily:字体族
fontSize:字体大小
fontStyle:字体样式,正常,倾斜，值为 enum('normal','italic')
fontWeight:字体粗细，值为 enum('normal','bold','100','200'...,'900')
letterSpacing:字符间隔
lineHeight:行高
textAlign:字体对齐方式,值为 enum('auto','left','right','center','justify')
textDecorationColor:貌似没效果，修饰的线的颜色
textDecorationLine:貌似没效果，字体修饰，上划线，下划线，删除线，无修饰，值为 enum("none",'underline','line-through','underline line-through')
textDecorationStyle:enum("solid",'double','dotted','dashed')貌似没效果，修饰的线的类型
writingDirection:enum("auto",'ltr','rtl')不知道什么属性，写作方向？从左到右？从右到左？
```

- 边框相关

```
borderStyle:边框样式
borderWidth:所有边框宽度
borderTopWidth:顶部边框宽度
borderBottomWidth:底部边框宽度
borderLeftWidth:左边边框宽度
borderRightWidth:右边框宽度
borderColor:边框颜色
borderTopColor:顶部边框颜色
borderBottomColor:底部边框颜色
borderLeftColor:左边边框颜色
borderRightColor:右边边框颜色
```

- 边框圆角

```
borderRadius
borderBottomLeftRadius
borderBottomRightRadius
borderTopLeftRadius
borderTopRightRadius
```

- Flex 布局相关

```
flex:number

flexDirection: enum('row','column','row-reverse','column-reverse') 属性决定主轴的方向（即项目的排列方向）。

flexWrap:enum('wrap','nowrap','wrap-reverse') 默认情况下，项目都排在一条线（又称"轴线"）上。flex-wrap 属性定义，如果一条轴线排不下，如何换行。

alignItems:enum('flex-start','flex-end','center','stretch') 属性定义项目在交叉轴上如何对齐。

alignSelf:enum('auto','flex-start','flex-end','center','stretch') 属性允许单个项目有与其他项目不一样的对齐方式，可覆盖

justifyContent:enum('flex-start','flex-end','center','space-between','space-around') 属性定义了项目在主轴上的对齐方式。

```

Flex 布局教程：语法篇   Flex 布局教程：实例篇

- 宽高

```
width
height
```

- 外边距：

```
marginTop:上
marginBottom:下
marginLeft:左
marginRight:右
margin:相当于同时设置四个
marginVertical:相当于同时设置 marginTop 和 marginBottom
marginHorizontal:相当于同时设置 marginLeft 和 marginRight
```

- 内边距

```
paddingTop:上
paddingBottom:下
paddingLeft:左
paddingRight:右
padding:相当于同时设置四个
paddingVertical:相当于同时设置paddingTop和paddingBottom
paddingHorizontal:相当于同时设置paddingLeft和paddingRight
```

# 总结二

RN 中基本都使用 flexbox 进行布局，但语法和常规的 CSS 不同：

- 属性名都使用驼峰结构，而不是中划线，如：alignItems，不能写 align-items
- RN 中 display 默认是 flex,另一个值是：‘none’
- RN 中 flexDirection 默认是 column
- 属性取值基本就两种：数值和字符串，数值类如 width 的写法是 width:200，不能带单位‘px’,与之类似的还有 height,marginTop,left 等在常规 CSS 中需要带 px 的属性；对于不带 px 的都要写成字符串的形式，例如 position:"absolute"
- 属性的写法：可带双引号，也可不带。如 position:"absolute"或者"position":"absolute"
- RN 中 CSS 规则之间用逗号","分隔，常规 CSS 中用分号";"
- 阴影的实现：RN 端不支持 box-shadow，用四个类似的属性代替 ios，Android 上用 elevation,elevation 不能设置阴影颜色，统一灰色

```
    shadowOffset: { width: 0, height: 5 },
    shadowRadius: 3,
    shadowColor: '#41464b',
    shadowOpacity: 0.1,
    elevation: 4

```

- RN 中 postion 只有‘relative’ 和 ‘absolute’ ；默认为‘relative’。在 Android 中如果子元素使用 absolute，且其宽高超过父元素，会被父元素的边界所截断
- RN 中所有基本组件默认宽度都是 100%，如 Text,View,TextInput。当其参与 flex 布局时，Text，TextInput 宽度会变为自身内容宽度
- View 与 div 类似，但 View 不能单独使用，必须包含其他组件
- box-sizing 默认值：'border-box'
  所有默认值如下：

```
box-sizing: border-box;
position: relative;
display: flex;
flex-direction: column;
align-items: stretch;
flex-shrink: 0;
border: 0 solid black;
margin: 0;
padding: 0

```
