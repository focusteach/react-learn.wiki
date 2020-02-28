# Webview 基础使用

官方[webview](https://reactnative.cn/docs/webview/)已单独放到[社区版](https://github.com/react-native-community/react-native-webview/blob/master/docs/Getting-Started.md)管理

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

# Webview 和 H5 交互的两种方式

## 方式 1：RN Webview 向 H5 注入 JS

此方式可作为 Webview 向 H5 端传递数据。
RN Webview 有以下属性，可以注入一段 js，然后在相应的时间调用。
`injectedJavaScript` 设置 js 字符串，在网页加载之前注入的一段 JS 代码。

| 类型   | 必填 |
| ------ | ---- |
| string | 否   |

思路：通过 `injectedJavaScript` 注入 JS ，在 H5 页面加载之后立即执行。相当于 webview 端主动调用 H5 的方法。
这里有个注意点，`injectedJavaScript` 注入的必须是 js。注入的内容可以是方法实现，也可以是方法名字
需要说明 1.其实注入函数名的时候，实际上注入的仍然是函数实现 2.当注入 js 方法名需要传递参数的时候，可提前将函数名作为字符串，函数参数作为变量，生成一个字符串，然后将此字符串注入。

H5 端

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<button onClick="hhh(abc)" style="margin-top: 100px;" id="hhhh">hhhh</button>
<button id="rrrrrr">rrrrrr</button>
<script>


alert(1111);
    function hhh(text) {
        var hideButon=  document.getElementById('rrrrrr');

        hideButon.innerHTML=text;
    }


    function yyy(text) {
        alert(text);
    }



</script>

</body>
</html>

```

RN 端

```

    render() {
        let text = this.props.navigation.state.params.authInfo;
        let text1 = `yyy('${text}')`;
        console.log(text1);
        return (
            <View
                style={{flex: 1, backgroundColor: 'white', marginBottom: SAFE_AREA_BOTTOM_HEIGHT}}>
                <WebView style={{flex: 1}}
                         ref='webView'
                    // source={{uri: this.props.navigation.state.params.url}}
                         injectedJavaScript={`${text1}`}

                         source={{
                             html: '<body>\n' +
                             '<button onClick="hhh()" style="margin-top: 100px;" id="hhhh">hhhh</button>\n' +
                             '<button id="rrrrrr">rrrrrr</button>\n' +
                             '<script>\n' +
                             '\n' +
                             '\n' +
                             '    function hhh(text) {\n' +
                             '        var hideButon=  document.getElementById(\'rrrrrr\')\n' +
                             '//            .style.display = \'none\';\n' +
                             '\n' +
                             '//        hideButon.style.display=\'none\';\n' +
                             '\n' +
                             '        hideButon.innerHTML="text";\n' +
                             '    }\n' +
                             '\n' +
                             '\n' +
                             '    function yyy(text) {\n' +
                             '//        var hideButon=\n' +
                             '            document.getElementById(\'hhhh\').innerHTML=text;\n' +
                             '//            .style.display = \'none\';\n' +
                             '\n' +
                             '        alert(text);\n' +
                             '\n' +
                             '        hideButon.innerHTML="text";\n' +
                             '    }\n' +
                             '\n' +
                             '\n' +
                             '\n' +
                             '</script>\n' +
                             '\n' +
                             '</body>'
                         }}

                    // onLoadEnd={() => {
                    //      this.refs.webView.postMessage(this.props.navigation.state.params.authInfo);
                    // }}
                >
                </WebView>
            </View>
        );
    }

```

这种方式和 OC 中 WKWebView 注入 JS 的原理基本一致。

## 方式 2：Webview 和 H5 相互发送监听消息

该方式可双向发送数据信息。

（1）RN 端向 H5 发送消息
首先 Webview 绑定`ref={webview => this.webview = webview}`

```

onLoadEnd={() => {
this.refs.webView.postMessage('RN 向 H5 发送的消息');
}}

```

也可可在其他任意地方获取 webview，执行`this.webview.postMessage('RN向H5发送的消息');`
H5 在加载的时候注册监听。

H5 监听`message` 注意这个监听的名字只能叫 message。

- in Android

```

window.onload = function() {
document.addEventListener("message", function(event) {
alert("This is a Entry Point Working in android");
init(event.data)
});
}

```

- in iOS

```

window.onload = function() {
window.addEventListener("message", function(event) {
alert("This is a Entry Point Working in iOS");
init(event.data)
});
}

```

（2）H5 向 RN 发送消息
RN Webview `onMessage` 属性

在 webview 内部的网页中调用 `window.postMessage` 方法时可以触发此属性对应的函数，从而实现网页和 RN 之间的数据交换。 设置此属性的同时会在 webview 中注入一个 postMessage 的全局函数并覆盖可能已经存在的同名实现。

网页端的 `window.postMessage` 只发送一个参数 data，此参数封装在 RN 端的 event 对象中，即 `event.nativeEvent.data`。data 只能是一个字符串。

webview 组件 在被官方放弃之后，react-native-webview 作为替换。
[react-native-webview 5.0 之后需要注入 js](https://github.com/react-native-community/react-native-webview/releases/tag/v5.0.0),
需要注入以下这段 js 用以替换 `window.postMessage`. H5 使用方法不变。

```

const injectedJavascript = `(function() {
    window.postMessage = function(data) {
        window.ReactNativeWebView.postMessage(data);
    };
    }
)()`;

```

| 类型     | 必填 |
| -------- | ---- |
| function | 否   |

实现过程：

H5 发送消息，此时只能传递 string 类型

window.postMessage('网页向 rn 发送的消息');
react-native 中接收消息

```

onMessage={(event) => {
    console.log(event.nativeEvent.data);
    }
}

```
