# 元服务ArkTS与H5交互跳转常见问题

**Q：元服务内不允许使用ArkWeb组件，且不支持registerJavaScriptProxy、runJavaScript等常规JSBridge注入接口，AtomicServiceEnhancedWeb组件加载的H5页面如何与ArkTS开发的页面通信？**

**A**：

* 方式一：通过元服务JS SDK直接调用（推荐，不需要ArkTS页面中转）。H5侧集成@atomicservice/aseweb-sdk，直接调用官方开放的固定JS方法（如has.asWeb.getEnv获取环境信息、has.login获取登录态、has.requestPayment发起支付等），适合获取用户信息、登录态、支付、账号等元服务开放能力类需求。仅覆盖官方开放的固定能力，无法调用开发者自定义的ArkTS方法。
* 方式二：通过双向消息通信（ASCF运行时2.0.4及以上）。H5页面调用[has.asWeb.postMessage](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/components-atomicserviceenhancedweb#hasaswebpostmessage)并指定options: { mode: 'realtime' }，AtomicServiceEnhancedWeb组件的onMessage()回调收到消息后执行ArkTS方法，再通过AtomicServiceEnhancedWebController的[postMessage](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/components-atomicserviceenhancedweb#postmessage)将结果回传，H5页面通过[has.asWeb.onMessage](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/components-atomicserviceenhancedweb#hasaswebonmessage)接收。这是不跳转页面即可调用自定义ArkTS方法并立即拿到返回值的通道。
* 方式三：[通过路由传参](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/web-upgraded-to-atomicserviceweb#通过路由传参)。在H5页面通过[has.navPathStack.pushPath](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/components-atomicserviceenhancedweb#hasnavpathstackpushpath)跳转到ArkTS页面，通过param传递参数，通过onPop回调接收ArkTS页面返回的结果。适合需要跳转到独立ArkTS页面后再回传结果的场景，注意页面栈切换会带来页面跳转开销。
* 方式四：[通过src传递参数](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/web-upgraded-to-atomicserviceweb#通过src传递参数)。在ArkTS页面执行完方法后，将结果通过src参数传递给H5页面。参数仅在页面加载时注入一次，无法支持H5运行中动态取数。

选型建议

* 只需要元服务已开放的固定能力（登录、支付、位置、设备信息等）时，优先用方式一，链路最短；
* 需要执行开发者自定义的ArkTS方法并立即拿到结果时，2.0.4及以上用方式二，更低版本用方式三；
* 只需要一次性下发初始化数据、且不需要运行中更新时，用方式四。

**Q：元服务H5页面集成元服务JS SDK，调用has.navPathStack.pushPath来跳转页面无响应。**

**A**：AtomicServiceEnhancedWeb未传入并绑定navPathStack路由栈信息。

**Q：元服务中能否使用ArkWeb组件与H5页面通信？**

**A**：元服务内必须使用AtomicServiceEnhancedWeb组件承载网页，官网明确不允许使用ArkWeb，否则元服务上架时会被审核拦截。海外元服务的ArkWeb使用限制请以对应区域站点及上架规范为准。

**Q：H5页面中如何跳转到元服务的ArkTS页面？**

**A**：需先区分承载网页的组件。网页由web-view组件（ASCF框架，hxml页面）加载时，在H5页面中引入@atomicservice/ascf-web-sdk，调用has.ascfweb.navigateTo即可跳转到元服务的ArkTS页面；网页由AtomicServiceEnhancedWeb组件（ArkTS页面）加载时，应引入@atomicservice/aseweb-sdk，调用has.navPathStack.pushPath跳转，且组件构造时需传入并绑定同一个navPathStack。

**Q：元服务中是否支持jsbridge？**

**A**：不提供registerJavaScriptProxy、runJavaScript等JSBridge注入机制，因此无法使用常规JSBridge方案。但可通过上述JS SDK直调、双向消息、路由传参、src传参实现同等通信能力；其中双向消息（2.0.4及以上）可用于自行封装"请求---应答"式的等价JSBridge。

**Q：元服务ArkTS页面与H5页面交互方法的适用版本与降级是什么？**

**A**：

|通信方式|依赖接口|最低ASCF运行时版本|
|:-----------|:-------------------------------------------------------------------------------------------------------|:----------|
|方式一：JS SDK直调|has.asWeb.、has.navPathStack.、has.router. 等|1.0.12|
|方式二：双向消息|has.asWeb.postMessage（mode: realtime）、AtomicServiceEnhancedWebController.postMessage、has.asWeb.onMessage|2.0.4|
|方式三：路由传参|has.navPathStack.pushPath（onPop）、NavPathStack.pop|1.0.12|
|方式四：src传参|AtomicServiceEnhancedWeb（src）|1.0.12|

H5页面可通过[has.asWeb.checkJsApi](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/components-atomicserviceenhancedweb#hasaswebcheckjsapi)探测当前运行环境是否支持指定接口，通过[has.asWeb.getEnv](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/components-atomicserviceenhancedweb#hasaswebgetenv)获取ascfVersion，据此在方式二与方式三之间做降级。

本文以ASCF运行时2.0.5为准，接口规格请以[AtomicServiceEnhancedWeb组件参考](https://developer.huawei.com/consumer/cn/doc/atomic-guides/components-atomicserviceenhancedweb)最新版本为准。

