# 元服务胶囊位置尺寸获取与覆盖问题排查

**Q：开发者如何获取元服务右上角胶囊尺寸和位置，用于页面UI设计，比如保证标题与胶囊对齐，增加引导浮层等？**

**A：**获取方式如下：

* 基于ArkUI开发元服务可以通过[getBarRect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-atomicservicebar#getbarrect15)接口获取元服务Menubar相对窗口的布局信息。
* 基于ASCF框架开发元服务可以通过[has.getMenuButtonBoundingClientRect](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/apis-menu#hasgetmenubuttonboundingclientrect)接口获取元服务Menubar相对窗口的布局信息。

**Q：应用审核被驳回，提示：UI组件被元服务的胶囊覆盖。**

**A：** 首先需要确定UI组件是否真的被胶囊所遮挡，可以通过开发者工具观察UI组件与胶囊位置是否重叠。若遮挡，则需调整组件位置，尝试将该页面放置在[Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation)容器组件中，Navigation一般情况下会自动避让系统UI。

