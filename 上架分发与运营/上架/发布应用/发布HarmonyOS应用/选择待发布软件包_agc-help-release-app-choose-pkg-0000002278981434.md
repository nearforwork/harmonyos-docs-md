# 选择待发布软件包

从上传的版本中选择需要发布的软件包。

## 前提条件

已[上传软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-upload-pkg-0000002277983368)，且软件包同时满足如下条件：

* "使用场景"为"测试和正式上架"。
* [合法性检测](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-upload-pkg-0000002277983368#section161521438134716)结果为"已达标"。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"应用上架 > 版本信息"下待发布的版本。
4. 进入"软件版本"区域，点击"版本选取"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/DgD_02CPQbavx8A0dHaaZQ/zh-cn_image_0000002718929766.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=40328CD345A0186C7E9E0784E3C42FD4196C8A4A9E4A60207F6D63B54F420090)

5. 弹出窗口将展示已上传的、通过合法性检测的软件包，选择待发布的软件包，点击"选取"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/93Xd60zwQRu4Vae21DcKkQ/zh-cn_image_0000002748529595.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=38CC1ACB23334CD6E929C56B2D0F66F6D80F5486803090A4DB655260DE418103)

6. 当您发布软件包的API Level ≥ 11时，可以设置是否对软件包进行加密。加密的影响、效果详细参见[应用加密](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/code-protect)。
   * 加密：用户在客户端安装的软件包为加密的，安全性较高。
   * 不加密：用户在客户端安装的软件包为不加密的，应用的启动速率较快。

   > 注意
   >
   > 如果应用的设备仅包含运动手表，则不支持加密。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/DzPgq4whSxKCvVPwl6_5qg/zh-cn_image_0000002718929768.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=97FF48CCEDBBB7FB3BE595D42E5D427BABC0EADA14BB5A04A08BA946A0519E98)
7. 当您的应用正式版本下架之后，再次上架时，选取软件包的版本号VersionCode需高于历史发布过的全网版本号。不满足要求的软件包无法选择，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/vVgiCWO_SdaBgPVU_s7Ueg/zh-cn_image_0000002718929770.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=47A3C570DB5F32C85E39BBF5D2179B94C5D1CE48C670F246B933174E1580C1E7)

