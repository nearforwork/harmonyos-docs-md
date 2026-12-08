# 调试周期性预加载

prefetch_test_tool是为周期性预加载功能提供的一种命令行工具，开发者集成预加载服务后，使用该工具可以更方便、更高效地进行周期性预加载功能测试和调试，提高开发效率，同时确保预加载服务的平稳运行。

当前命令行工具支持的命令集如下：

|命令名|描述|
|:----------------|:---------------|
|[getcache](#调试命令)|提供获取周期性预加载数据的能力。|

## 调试准备

使用命令行工具调试周期性预加载之前，需要完成以下准备工作：

* 您已在开发者联盟官网注册账号并通过实名认证，详情请参见[注册认证](https://developer.huawei.com/consumer/cn/doc/app/hdc-registration-verification-0000002722787594)。

* 您已在本地安装DevEco Studio 5.0.3 Release及以上版本。

* 手机/平板终端设备的ROM版本已升级至HarmonyOS 6.0.0 Beta5及以上版本。

* 设置HAP包的"Build Mode"为"debug"，且已[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/bGhKctDCTMOo-OvPcBuudQ/zh-cn_image_0000002829747901.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=28D166F6AE589670DF4DDF191D2411BA86341F4C0A6D533158F54A9FC6595CDB)

## 切换shell环境

prefetch_test_tool命令行工具基于hdc shell调试，需要切换到hdc shell命令环境。

1. PC连接调试设备。连接方式请根据实际情况选择，详情请参见[设备连接管理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#设备连接管理)。

2. 打开DevEco Studio，菜单栏选择"View > Tool Windows > Terminal"进入Terminal窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/i0_iD8XSQzm56wqur0rnqg/zh-cn_image_0000002801308048.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4720B6F411FBF49D16A0ADA7D2B62C4A6073AE56BC15F92AC43E9B178B1DCFC)
3. 输入hdc shell，切换到hdc shell命令环境。切换过程中如果出现报错，请参见[常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#常见问题)排查解决。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/-ve1rNt4R3mZnNyAHUr6XA/zh-cn_image_0000002801148106.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=6549A4D2CA03855ED3C1741C0B7FD692F25BD55B609F4312CDCBB843352F3775)

## 调试命令

命令名"getcache"，提供获取周期性预加载数据的能力。

### 命令格式

```shell
cf_prefetch getcache -m <bundlename>
```

### 命令选项

|命令选项|必填(M)/选填(O)|描述|示例|
|:---|:----------|:--------------------------------------------|:---------------------------------------------|
|-m|M|应用包名。此处的包名需要与您在HarmonyOS 开发者中心创建应用时配置的包名保持一致。|cf_prefetch getcache -m com.huawei.hms.xs.test|

## 调用示例

### 正常场景

* 输入cf_prefetch help，获取命令行工具的使用说明。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qyry2hcyTSG9sLqcarmD_g/zh-cn_image_0000002829707961.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=0015B567253A263D3A500BF3FADF48EE3834A247292503E55DFBE19215C6FFEA)
* 输入cf_prefetch getcache -h，获取getcache命令支持的参数信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/c4qhDjSVTdeOqsTUUYwV5g/zh-cn_image_0000002829747903.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DDE9C7405175C0C0A18E24F1731A5C623F82D4CC4CBC675F5A795E56A39C161)
* 输入cf_prefetch getcache -m <bundlename>，立即向云侧请求获取一次周期性预加载数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/vnnXWHx0T5258hMWxVTLxw/zh-cn_image_0000002801308050.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=F167368E9C41FD75ED2C35F81850903333284A94C869159FBBEECDF9B63205FF)
  > 说明
  >
  > 如果返回结果中的"fetch data timestamp"不是当前时间，则表示仍为上一次成功拉取数据的时间戳，此次数据拉取失败，请参见[异常场景](#异常场景)排查。

### 异常场景

* 链路不通，例如无网络情况；或周期性预加载配置不正确。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/YEO9dJz2SmegZVI3ZT9XKw/zh-cn_image_0000002801148108.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FEF56F04DE4EC625FC26F1A797093A2A8AE714AC6AB1458D51B7AE0D841B59B)
* 命令行工具内部错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/Gpmrlq90SkasFYvyZYI9Sg/zh-cn_image_0000002829707963.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C5004A41919C79573DB0C5DFFA0D15EC9FB0C40881C4D50693C060FC41C37AA)
* HAP包非debug调试模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/mshpHprERr2B6WV30rFjKA/zh-cn_image_0000002829747905.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3D2C42C80981B77A7CDD8ED505DFC6188EDF15220206A1A6E5F8A36A3FB9485)
* 应用包名输入错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/3CumiKswTJC8kq-VDmE5SA/zh-cn_image_0000002801308052.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAE742E24FCDE3893283D6D26A9CDA07BB3F342EC6C4770AFF8B719D570C696A)

