# FA模型config.json配置错误编译报错问题排查

**Q：编译报错"Failed to obtain the module type."如何解决？**

**A**：错误描述：未找到指定的模块类型。

可能原因：在FA模型中，config.json文件中的module/distro/moduleType字段缺失或配置错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/swafKztiR8mub1Vv0ss6Tw/zh-cn_image_0000002793773235.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C6BF59A9AB91FC73050C37333102922F9E6FFADE9BAF7EE1E102A30F8143E9D "点击放大")

解决措施：确保在FA模型的config.json文件中，module/distro/moduleType字段存在且配置正确。

