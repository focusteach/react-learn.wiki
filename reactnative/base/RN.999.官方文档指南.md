# [组件](https://reactnative.cn/docs/components-and-apis/#%E5%9F%BA%E7%A1%80%E7%BB%84%E4%BB%B6)

## 容器组件

- [View](https://reactnative.cn/docs/view/)
- [滚动视图](https://reactnative.cn/docs/scrollview/)
- [简单列表 FlatList](https://reactnative.cn/docs/flatlist/)
- [分组列表 SectionList](https://reactnative.cn/docs/sectionlist/)

## 基础组件

- [文本](https://reactnative.cn/docs/text/)
- [图片](https://reactnative.cn/docs/image/)
- [文本输入](https://reactnative.cn/docs/textinput/)
- [按钮](https://reactnative.cn/docs/button/)

## Webview

官方[webview](https://reactnative.cn/docs/webview/)已废弃，推荐使用[社区版](https://github.com/react-native-community/react-native-webview/blob/master/docs/Getting-Started.md)

- 安装

  ```
  yarn add react-native-webview
  ```

> ios

```
cd ios
pod install
```

> 安卓 android/gradle.properties

```
android.useAndroidX=true
android.enableJetifier=true
```

- 使用

  ```
  import {WebView} from 'react-native-webview';
  ```

  ```
  <View style={{flex:1}}>
           <WebView style={styles.webview_style}
          source={{uri: url}}
          startInLoadingState={true}
          domStorageEnabled={true}
          javaScriptEnabled={true}
          >
          </WebView>
  </View>

  ```

# 基础

## 样式

- [样式](https://reactnative.cn/docs/style/)
- [高度与宽度](https://reactnative.cn/docs/height-and-width/)
- [使用 Flexbox 布局](https://reactnative.cn/docs/flexbox/)
- [布局属性](https://reactnative.cn/docs/layout-props/)

## 其他

- [图片使用](https://reactnative.cn/docs/images/)
- [平台定制](https://reactnative.cn/docs/platform-specific-code/)
- [动画使用](https://reactnative.cn/docs/animations/)
- [手势使用](https://reactnative.cn/docs/gesture-responder-system/)
- [定时器](https://reactnative.cn/docs/timers/)
- [颜色使用](https://reactnative.cn/docs/colors/)
- [网络库 fetch](https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API)
- [websocket](https://developer.mozilla.org/zh-CN/docs/Web/API/Websockets_API)
- [键盘遮挡](https://reactnative.cn/docs/keyboardavoidingview/)
- [模态](https://reactnative.cn/docs/modal/)
- [下拉刷新](https://reactnative.cn/docs/refreshcontrol/)
- [IOS 刘海屏](https://reactnative.cn/docs/safeareaview/)
- [状态栏](https://reactnative.cn/docs/statusbar/)
- [真机运行](https://reactnative.cn/docs/running-on-device/)

# 进阶

- [性能改进](https://reactnative.cn/docs/performance/)
- [老项目集成](https://reactnative.cn/docs/integration-with-existing-apps/)
- [RN 版本升级](https://reactnative.cn/docs/upgrading/)
- [RN 源码编译](https://reactnative.cn/docs/building-from-source/)

# 原生相关

## 原生模块

- [IOS 原生模块](https://reactnative.cn/docs/native-modules-ios/)
- [Android 原生模块](https://reactnative.cn/docs/native-modules-android/)

## 原生 UI 组件

- [IOS 原生 UI 组件](https://reactnative.cn/docs/native-components-ios/)
- [Android 原生 UI 组件](https://reactnative.cn/docs/native-components-android/)

```

```
