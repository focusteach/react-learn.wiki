**React Native Cli**

# android
## windows
### 安装依赖软件
choco install -y nodejs.install python2 jdk8

- 设置环境变量

```
JAVA_HOME=C:\Program Files\Java\jdk1.8.0_231
```

### 安装android studio
https://developer.android.google.cn/studio/

* 安装Android SDK （Appearance & Behavior → System Settings → Android SDK.）
- Tab页 SDK Platforms， 选中Show Package Details
  
` Android 9 (Pie) SDK `
```
 Android SDK Platform 28
 Intel x86 Atom_64 System Image 
 or 
 Google APIs Intel x86 Atom System Image
```
- Tab页 SDK Tools，选中Show Package Details

 ` Android SDK Build-Tools`
```
 28.0.3
```

最终选择安装项：
```
- Intel x86 Atom_64 System Image revision 4
- Android SDK Build-Tools 28.0.3 version 28.0.3
- Android SDK Platform 28 revision 6
```

*  环境变量
```
  ANDROID_HOME=c:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk
  PATH=PATH;c:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk\platform-tools

```


# ios
## 安装node, watch, yarn, xcode
```
brew install node
brew install watchman
npm install -g yarn
```