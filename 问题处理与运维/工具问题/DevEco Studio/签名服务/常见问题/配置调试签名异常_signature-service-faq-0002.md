# 配置调试签名异常

**Q：提示"Bundle name *** does not exist."的原因和解决措施是什么？**

**A**：报错原因：上传的应用/元服务在HarmonyOS 开发者中心中不存在，导致校验失败。

解决措施：

方式一：

1. 点击报错信息弹窗中"AddApp ID"，在DevEco Studio界面添加应用/元服务的基本信息，点击OK。
   * Project：项目名称。可以输入一个新项目名称，或在下拉框中选择已有项目。
   * App type：应用类型为HarmonyOS应用/元服务。
   * App name：华为应用市场详情页展示的名称。
   * App package name：应用包名。App type为HarmonyOS应用时，才需要填写该字段。字段内容跟工程的Bundle name一致，不支持修改。
   * App category：应用分类。关于应用/元服务名称、包名的要求请参考[操作步骤](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506#section1772711713288)、[创建元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-atomic-service-0000002247795706)。
2. 应用/元服务添加完成后，再进行签名。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/CigK4xR7SCerS-xtYYYwOA/zh-cn_image_0000002801599759.png?HW-CC-KV=V1&HW-CC-Date=20261225T062449Z&HW-CC-Expire=31536000000&HW-CC-Sign=B84220E7CDD95D0A716F0199114976EC8AF7039A46644A28DAC306445100F6B8 "点击放大")

方式二：

1. 进入HarmonyOS 开发者中心创建应用/元服务，创建时包名和DevEco Studio创建应用时的Bundle name一致。创建过程具体可参考[操作步骤](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506#section1772711713288)、[创建元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-atomic-service-0000002247795706)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/7T6Gj8dxQW2UaxlB3VWPQw/zh-cn_image_0000002772519876.png?HW-CC-KV=V1&HW-CC-Date=20261225T062449Z&HW-CC-Expire=31536000000&HW-CC-Sign=F04FC377F93CF2F94B7A29E6BAE64231E653F7A8212913ED8FDCCCBEE9E111B5 "点击放大")
2. 创建完成后，返回DevEco Studio界面重新签名。

**Q：提示"Bundle name *** is already in use. Choose a different name, or use the team account that owns it."的原因和解决措施是什么？**

**A**：报错原因：

场景一：在应用市场中应用名称具有唯一性，应用名称（包名）不可重复。包名被其它应用使用。

场景二：应用名称被其它团队使用，开发者不在该团队。

解决措施：

方式一：修改包名。根据提示信息添加应用，再进行签名。

方式二：

1. 加入目标团队，具体可参考[添加成员账号](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-team-account-guide-0000002752529227#section1674403322314)。
2. 加入团队成功后，将Team修改为目标团队。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/IdomFllJToefv20AQhZI6Q/zh-cn_image_0000002772519878.png?HW-CC-KV=V1&HW-CC-Date=20261225T062449Z&HW-CC-Expire=31536000000&HW-CC-Sign=8430104A575AEC9C3B446B87A68A69CE26CE782567562B3CC7C91298003441E4 "点击放大")

**Q：提示"Failed to find the capabilities.Check the following configurations: Networkconnection,HTTP Proxy,etc."的原因和解决措施是什么？**

**A**：报错原因和解决措施：

场景一：网络连通问题，请先检查和配置网络，再进行签名。配置网络具体请参考[配置Proxy代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section10369436568)。

场景二：应用没有开放能力管理和ACL权限设置项，需要重新创建应用，再进行签名。查看设置项和创建应用的操作如下：

1. 进入[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击开发与服务，选择应用所在的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/GzayMgPjQ5mZMzgqBZjguA/zh-cn_image_0000002801759665.png?HW-CC-KV=V1&HW-CC-Date=20261225T062449Z&HW-CC-Expire=31536000000&HW-CC-Sign=15ABC4A6738BFBA2CF883796BBA3AF105E8C7A87B73F0318B468B8C9FF562810 "点击放大")
2. 选择应用，查看应用的开放能力管理和ACL权限设置项。若两个设置项不存在，需重新创建HarmonyOS应用和添加APP ID，具体请参考为HarmonyOS应用创建APP ID。

参考链接：[操作步骤](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506#section1772711713288)。

**Q：提示"Failed to verify the bundle name. Check your network connection or try again after configuring a proxy."的原因和解决措施是什么？**

**A**：报错原因和解决措施：

场景一：网络连通问题，请先检查和配置网络，再进行签名。配置网络具体请参考[配置Proxy代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section10369436568)。

场景二：在DevEco Studio退出登录，重新登录，再进行签名。

