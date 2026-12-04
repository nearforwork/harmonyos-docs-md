# 元服务AtomicServiceEnhancedWeb如何调试前端页面

## 问题现象

元服务使用AtomicServiceEnhancedWeb组件时，如何调试前端页面？

## 背景知识

[AtomicServiceEnhancedWeb](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomicserviceweb-guidelines#atomicserviceenhancedweb)是[AtomicServiceWeb](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-atomicservice-atomicserviceweb)的增强版，为开发者提供Web页面加载、页面交互、更多H5高阶开放能力等，保障开发者在H5混合ArkTS开发的场景有更加连续的体验。在元服务内，可使用AtomicServiceEnhancedWeb组件显示Web页面，且需要[配置业务域名](https://developer.huawei.com/consumer/cn/doc/atomic-guides/agc-help-harmonyos-business-domain)。AtomicServiceEnhancedWeb不需要注入ASCF框架即可运行，具体参考[开发指南](https://developer.huawei.com/consumer/cn/doc/atomic-guides/develop-atomicserviceenhancedweb)。

## 解决方案

AtomicServiceEnhancedWeb组件支持和ArkWeb一样的devtools调试能力，具体操作步骤如下：

1. 在DevEco Studio中找到当前元服务的进程id。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/cJfo7wbJRwu5kuMeoSqcnQ/zh-cn_image_0000002628558362.png?HW-CC-KV=V1&HW-CC-Date=20261125T081905Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1E96B6C1B062C0A7563420266E2D59BA718DE56620A4B484CF074C2FD68DB65 "点击放大")

2. 在命令行里执行如下命令转发端口： hdc fport tcp:9222 localabstract:webview_devtools_remote_18526。

   > 说明
   >
   > "webview_devtools_remote_"后面的数字（18526）为第一步查到的元服务进程号。
3. 在Chrome浏览器上输入chrome://inspect/#devices，[打开调试工具页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-debugging-with-devtools#在chrome浏览器上打开调试工具页面)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/OIi9TWu9SW-o1SRspgZNcA/zh-cn_image_0000002628398450.png?HW-CC-KV=V1&HW-CC-Date=20261125T081905Z&HW-CC-Expire=31536000000&HW-CC-Sign=31CB212F83FBE9F986378A0F697E50B3D1E622D1D0E9253AC1E2506F0CD665DF "点击放大")
4. 点击inspect开始调试页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/nEeTSdiBQIqETf4JJkH5Vg/zh-cn_image_0000002658917673.png?HW-CC-KV=V1&HW-CC-Date=20261125T081905Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAE0BC5460174BEECBC508A763B323B44AE643145B154660E7EC9B0555EDC453 "点击放大")

## 常见FAQ

Q：如何判断hdc fport是否执行成功，有哪些常见的返回信息？

A：hdc fport命令执行成功会输出Forwardport result:OK，其他返回信息详见[创建正向端口转发任务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#创建正向端口转发任务)介绍。

