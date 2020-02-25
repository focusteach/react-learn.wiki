# 新建项目

## 创建工程
```
react-native init projectname
```

## 运行
> cd 到工程目录
### 模拟器调试运行
```
  react-native run-ios
```
or
```
  yarn ios
```
## 真机调试运行
* cd 到ios目录
* 打开工程名.xcworkspace
* 修改工程属性Signing
  > 分别对targets 下的 工程名, 工程名Tests做如下修改
  * 修改Team
  * 修改bundle identifier
* 选中真机运行
  * mac上会启动一个terminal运行nodejs服务，用于react代码热更新
  * 个人账号：手机上设置信任：设置>通用>设备管理
* 代码更新
  * 运行后可以不用继续开着xcode，不用接usb，是通过网络来更新js代码的
  * 摇动手机，在出来的菜单中，Configure Bundler也可以设置nodejs服务及端口
  * 修改js代码即可实时更新到手机中
  
# 集成项目
> TODO