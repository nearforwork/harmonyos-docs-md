# 通用云开发模板

## 适用范围

|模板名称|通用云开发模板（[CloudDev]Empty Ability）|
|-------|---------------------------------------------------------------------------------------------------------------------------------|
|模板说明|DevEco Studio内预置的端云一体化开发模板。当前使用Cloud Foundation Kit（云开发服务，包括云函数、云数据库和云存储）搭建了基础的演示项目，不含业务属性。您可参考模板学习如何进行基础的端云工程开发，后续开发时可删除预置的页面代码。|
|支持的应用类型|* HarmonyOS应用 * 元服务|

## 效果图

以下为通用云开发模板主要功能模块的效果图。

|功能模块|效果图|功能说明|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
|云函数|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/YBt985nFRQSXNGFBwfYxdA/zh-cn_image_0000002279416936.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4B4C788091EA288A8D02C9FF917F2351A41CD135E8801DBA8EE00C917DBF898 "单击放大")|点击"Generate Global Unique ID"时，调用云函数SDK执行部署在HarmonyOS 开发者中心的云对象"id-generator"，生成UUID。|
|云数据库|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/PkvDZGa0T0-3qO7DKmQHVw/zh-cn_image_0000002533828117.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=140D445734615E409F7C735E3476C2F120700C7C67CD18767A051BA3B8936A5A "单击放大")|点击"New"创建数据，可在HarmonyOS 开发者中心查看到创建的数据。|
|云存储|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/TmfLKSm5RZmGW3QtFqiqiw/zh-cn_image_0000002279426024.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6F451A4FD4A19A66C519B00B05B0283114585C72A97FF72D65E754AC4A9E0E7 "单击放大")|点击"Upload Image"上传本地图片，成功后可获取图片链接。|

## 体验模板

如您希望在设备上亲自体验该模板的功能和页面效果，可按如下流程操作：

1. [使用模板创建端云一体化开发工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-devproject)。
2. [将云侧工程一键部署至HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploy)。
3. 配置云存储安全策略。 由于端云一体化开发工程的初始化代码未[配置AccessToken](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cloudfoundation-cloudcommon#getaccesstoken)，因此您还需配置云存储的安全策略为始终可读写，否则会导致云存储无法上传文件。具体操作如下：

   1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
   2. 在左上角的应用列表中点击"切换至项目"，选择您的项目。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/LpbDdWZHRgGaI-FAnt6BPg/zh-cn_image_0000002765419093.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=39D642C0B33C4D81E47A467F351E18C8CE983BB2B6E42E7541055DFED34D9DB4)
   3. 选择"开放能力配置 > 云存储"，进入云存储页面。
   4. 选择"安全"页签，在"配置策略"页面修改默认安全策略为始终可读写后，点击"发布"。

      ```screen
      agc.cloud.storage[
          match: /{bucket}/{path=**} {
              allow read, write: if true;
          }
      ]
      ```

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/Qab9s67zQJy54TPjXuDLDw/zh-cn_image_0000002492564672.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EDFA4FB5EB134357F00DD7E17CC11CE533CF46A10F143A741AFE7DA75B81BD5)

4. 将模板工程推包到手机上，在手机上开通应用访问数据权限，即可开始体验模板。 注意
   >
   > 当前自动签名仅支持"[关联注册应用进行签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto#section6333421192714)"方式。
   >
   > 如使用模拟器体验，请参考[使用模拟器调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-emulator)操作。

