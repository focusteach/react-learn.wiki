# 官网
地址： https://umijs.org/zh/


# 特性

* 📦 开箱即用，内置 react、react-router 等
* 🏈 类 next.js 且功能完备的路由约定，同时支持配置的路由方式
* 🎉 完善的插件体系，覆盖从源码到构建产物的每个生命周期
* 🚀 高性能，通过插件支持 PWA、以路由为单元的 code splitting 等
* 💈 支持静态页面导出，适配各种环境，比如中台业务、无线业务、egg、支付宝钱包、云凤蝶等
* 🚄 开发启动快，支持一键开启 dll 等
* 🐠 一键兼容到 IE9，基于 umi-plugin-polyfills
* 🍁 完善的 TypeScript 支持，包括 d.ts 定义和 umi test
* 🌴 与 dva 数据流的深入融合，支持 duck directory、model 的自动加载、code splitting 等等

# 安装
## 安装umi
```
yarn global add umi
```

## 安装create-umi脚手架
### 依赖

* windows : 以管理员身份运行powershell， 安装win10sdk,umiui中嵌入的命令行工具使用到，如果不用可以不装
```
npm install --global --production windows-build-tools
```

* MacOS
```
sudo rm -rf $(xcode-select -print-path)
xcode-select --install
```

### 安装脚手架
```
yarn create umi
```
OR
```
npm install create-umi -g
```

# 开发
## 创建工程
### 在***新目录***下使用 

```
yarn create umi
```

### 通过umiui 创建

```
umi ui
```

## 创建页面
```
umi g page index
```

# 启动
```
umi dev
```

# 发布
```
umi build
```

## 本地验证
```
yarn global add serve
```

```
serve ./dist
```


# 部署
```
yarn global add now
```

```
now ./dist
```

# 其他
## 测试
```
umi test

```

## 配置检查
```
umi inspect
```