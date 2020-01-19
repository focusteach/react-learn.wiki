> 特性

1. 易学易用，仅有 6 个 api，对 redux 用户尤其友好，配合 umi 使用后更是降低为 0 API
2. elm 概念，通过 reducers, effects 和 subscriptions 组织 model
3. 插件机制，比如 dva-loading 可以自动处理 loading 状态，不用一遍遍地写 showLoading 和 hideLoading
4. 支持 HMR，基于 babel-plugin-dva-hmr 实现 components、routes 和 models 的 HMR


> 阿里已废弃，推荐使用umi

```
dva-cli is deprecated, please use create-umi instead, checkout https://umijs.org/guide/create-umi-app.html for detail.
如果你是蚂蚁金服内部用户，请使用 bigfish 创建项目，详见 https://bigfish.alipay.com/ 。
```