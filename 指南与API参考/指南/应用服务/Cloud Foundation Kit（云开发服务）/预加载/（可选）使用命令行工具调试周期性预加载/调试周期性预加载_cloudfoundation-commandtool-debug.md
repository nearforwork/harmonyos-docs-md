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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/wV-sHpO6T9mgzCDbwamvgA/zh-cn_image_0000002838524743.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDBC20166977574BAEC7EE87158EB89A30808FA723B2592FE6B0B994F4A9DCFA)

## 切换shell环境

prefetch_test_tool命令行工具基于hdc shell调试，需要切换到hdc shell命令环境。

1. PC连接调试设备。连接方式请根据实际情况选择，详情请参见[设备连接管理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#设备连接管理)。

2. 打开DevEco Studio，菜单栏选择"View > Tool Windows > Terminal"进入Terminal窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/a4DhzVkbR6SLXVKHDQH3dw/zh-cn_image_0000002810524842.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=64CD4E7D2245C214D97D9721DBA06C4C299DC194FB22F457A51E793903F1A6F1)
3. 输入hdc shell，切换到hdc shell命令环境。切换过程中如果出现报错，请参见[常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#常见问题)排查解决。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/ujl2EZGCT2CVhGAFk8maiA/zh-cn_image_0000002838484775.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8CB0B9137FEDADDF5B2870A24BB3C799DC80BAF4DB0DC2118DCD8D02AFE74D1)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/1-RcZk_7Q4SFoJ3r8HCZGw/zh-cn_image_0000002810364848.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=01E219D3B43EC3C2ED3EE4BFB00BEC0CA692B775185F0D3C868E1DB320CD9942)
* 输入cf_prefetch getcache -h，获取getcache命令支持的参数信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/P_91olUGQEWnjE4kV5fOvQ/zh-cn_image_0000002838524745.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=E00DF7070944374E7DC5AD68F3E8332E52CBAE5B12943637983A4ED51D1713D5)
* 输入cf_prefetch getcache -m <bundlename>，立即向云侧请求获取一次周期性预加载数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/F9OCd1ETQJqYvYIUdpDPRQ/zh-cn_image_0000002810524844.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA88D4BFD07095B2C13B6C767F04B91F2C5E42C4EE74532DF61DE46DC8B6059F)
  > 说明
  >
  > 如果返回结果中的"fetch data timestamp"不是当前时间，则表示仍为上一次成功拉取数据的时间戳，此次数据拉取失败，请参见[异常场景](#异常场景)排查。

### 异常场景

* 链路不通，例如无网络情况；或周期性预加载配置不正确。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/7Hm4JRoKQ_6sFoNa2TWL6Q/zh-cn_image_0000002838484777.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=838B095BE8EA8EFCA7C16A20E2D3CCA69585D7E0077E5DB2D1F974A1DABD1265)
* 命令行工具内部错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/K6sGGtorR7KKZTMKhxm6Yw/zh-cn_image_0000002810364850.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=1949A9AE4A6152493C8ABE11D2FF4FD9C08A4922F6A47C3589395B7ED541FCA9)
* HAP包非debug调试模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/6yNdokiaSx2QJWt-d6BAOg/zh-cn_image_0000002838524747.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7695F6A16BDBE575997AF82A6D4EA7390A753C6DC6C6E455D900F8E74D1762D)
* 应用包名输入错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/NzMhwhWpRlqzS0b8MOHV4w/zh-cn_image_0000002810524846.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=8644D78A7A1DFB5D7EA41036E3CF0B5AF9A0A86CEA116A0B1664F075E2035052)

