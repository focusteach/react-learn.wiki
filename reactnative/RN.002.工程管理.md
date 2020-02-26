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

### 运行

- cd 到 ios 目录
- 打开工程名.xcworkspace
- 修改工程属性 Signing
  > 分别对 targets 下的 工程名, 工程名 Tests 做如下修改
  - 修改 Team
  - 修改 bundle identifier
- 选中真机运行
  - mac 上会启动一个 terminal 运行 nodejs 服务，用于 react 代码热更新
  - 个人账号：手机上设置信任：设置>通用>设备管理

### 调试

- 打开调试

  - 在模拟器 command + D 打开
  - 真机 摇动手机

- 代码更新

  - 运行后可以不用继续开着 xcode，不用接 usb，是通过网络来更新 js 代码的
  - 摇动手机，在出来的菜单中，Configure Bundler 也可以设置 nodejs 服务及端口
  - 修改 js 代码即可实时更新到手机中

# 集成项目

> TODO
