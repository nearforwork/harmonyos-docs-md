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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/B3ublXKwQWedd4WYuXpU8Q/zh-cn_image_0000002812585992.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC3D9A3500D4A462143130874F55145059104F1146BAE4EC698D3133FD63F259)

## 切换shell环境

prefetch_test_tool命令行工具基于hdc shell调试，需要切换到hdc shell命令环境。

1. PC连接调试设备。连接方式请根据实际情况选择，详情请参见[设备连接管理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#设备连接管理)。

2. 打开DevEco Studio，菜单栏选择"View > Tool Windows > Terminal"进入Terminal窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/9y6MvhT6Qqeda8ARIFdH1w/zh-cn_image_0000002812745996.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDA236D19C172E7BC6D64B1B7CB0C42FC1BE79347C7100247B6E0D650DD623EA)
3. 输入hdc shell，切换到hdc shell命令环境。切换过程中如果出现报错，请参见[常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#常见问题)排查解决。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/KmAPy0x7QMiYixq14Bvmwg/zh-cn_image_0000002840745839.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C45912DE94081269ACF46682D70A74D8BB9ABA59AB4848C85B5B9F6304E5957)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/63-auUxtSAm0jGSZCIYTuA/zh-cn_image_0000002840625849.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6ECD0A073F942A7547F86183CA51CD1F0D989846FA9C54C9393228F5AD69A29)
* 输入cf_prefetch getcache -h，获取getcache命令支持的参数信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/37-1xGSTSA22BcJzzKGMng/zh-cn_image_0000002812585994.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=927027C1D50F3A057EFBAE80D5938D87D8DE31CAB76FCF5388FE9EAF2FE4A22D)
* 输入cf_prefetch getcache -m <bundlename>，立即向云侧请求获取一次周期性预加载数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/5KaetFNXQsmp_s5o4os6Gw/zh-cn_image_0000002812745998.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D3C9A6B2F03E4769A1DE4FD124243BCB97A7A033208657748375F3B6F467919)
  > 说明
  >
  > 如果返回结果中的"fetch data timestamp"不是当前时间，则表示仍为上一次成功拉取数据的时间戳，此次数据拉取失败，请参见[异常场景](#异常场景)排查。

### 异常场景

* 链路不通，例如无网络情况；或周期性预加载配置不正确。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/7wq3jkwuTKS8p0i9i7WcgA/zh-cn_image_0000002840745841.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE9DED1A9857E22BB1B4538E28641001FBB49D2CAE09D065598F1EC157F74AA8)
* 命令行工具内部错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/zt5JGi4ZTam2f5SjmLXXvw/zh-cn_image_0000002840625851.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=8620866CBCF530837D25B915B496CE1F6645710AB0BDEF8164DABB3063C723C8)
* HAP包非debug调试模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/V1nqIe8JRG6ASvuAOaG6mw/zh-cn_image_0000002812585996.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=E53B52427E6F8F2D43C12B91E78CC2645D26AA71D55067F4633515D16773B935)
* 应用包名输入错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/WaPuFrUXQFGN0p_EguJChw/zh-cn_image_0000002812746000.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=969D92CC0BD4E6F5C9C605CEFD9FEA9E6B413BE54829CEC72D6FB24EA9F2EF9C)

