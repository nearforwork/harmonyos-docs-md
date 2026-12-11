# Release包混淆开启后运行异常问题排查

**Q：debug包功能正常，release包开启混淆后应用功能运行异常，页面白屏，崩溃，如何排查？**

**A**：解决措施：

在主模块下的obfuscation-rules.txt文件中配置-disable-obfuscation选项关闭混淆，确认问题是否由混淆引起。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/Cxq6lyZRTRK4KAQ8lHS_AA/zh-cn_image_0000002765026946.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=612AE6A41FE1D8945055042D6C76397FCA7FC0CA01FEFC335E5B394E754B77D4 "点击放大")

如果关闭混淆后，功能恢复正常，可以使用DevEco Studio的混淆助手来辅助配置混淆白名单。

参考链接：[通过混淆助手配置保留选项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-build-obfuscation#section19439175917123)。

