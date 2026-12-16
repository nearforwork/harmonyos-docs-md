# FA模型config.json配置错误编译报错问题排查

**Q：编译报错"Failed to obtain the module type."如何解决？**

**A**：错误描述：未找到指定的模块类型。

可能原因：在FA模型中，config.json文件中的module/distro/moduleType字段缺失或配置错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/swafKztiR8mub1Vv0ss6Tw/zh-cn_image_0000002793773235.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BE233A2C2CDBA637C50791761B7EFB2C6B4B9D1C2B8577AB22225B896DE8BA2 "点击放大")

解决措施：确保在FA模型的config.json文件中，module/distro/moduleType字段存在且配置正确。

