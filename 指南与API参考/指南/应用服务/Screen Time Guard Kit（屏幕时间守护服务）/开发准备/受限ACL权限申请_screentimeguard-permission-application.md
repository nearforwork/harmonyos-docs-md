# 受限ACL权限申请

调用Screen Time Guard Kit相关能力之前，需要确保已获取ACL权限："ohos.permission.MANAGE_SCREEN_TIME_GUARD"，该权限允许应用调用屏幕时间守护相关接口，进行屏幕使用限制、应用访问控制、管控使用时间等操作。具体申请和配置过程如下。
> 说明
>
> 该权限申请入口目前仅对企业开发者开放，个人开发者不可见。

1. 在 [申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)和[发布Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)之前，需要[申请相应的ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。

2. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击"开发与服务"，在项目列表中找到对应的项目，并点击选择您需要申请ACL权限的应用。在"项目设置"页面，选择"ACL权限"页签，开始为应用申请ACL权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/2cQUxmdzT9qFJX32XDiD8g/zh-cn_image_0000002805986692.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA1F009AF08BC2B799E55A09551141BD5ED66432DD1BCA493E1FC7E42A321701)
3. 在核对注意事项后，在"未获取权限"区域中勾选"我已知晓"。在权限搜索框中输入"ohos.permission.MANAGE_SCREEN_TIME_GUARD"，查找并勾选权限，提交申请。

4. 根据实际业务需求填写使用场景并提交，审批时间为3个工作日。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/YOqi9bXbRq-m5xOmdfp-2g/zh-cn_image_0000002834466375.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ECB4E99D4D89E49079D68C6428DEBA460FE9F0E321D55D190E442F9C5429A40)
5. 权限申请通过后，在申请profile文件时，在"申请权限"栏选中"受限ACL权限（HarmonyOS API9及以上）"选项，点击"查看"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/rB0-m8HuQAS7dSeQfrMOww/zh-cn_image_0000002806146622.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=046B6B42B9A82899BAF1029A15197C4C4891BC0231B1F792EA8BFF5ED1B860D8)
6. 在弹出的"选择受限ACL权限"窗口可以看到已申请的权限，勾选后点击确定。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/cbtQCDvpTEOGsMgyUC_tWg/zh-cn_image_0000002834386383.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E383892F49A610B3ADEA584614EEA33B2C6570BD8B754EC32298AD254D096D8)
7. 选择权限后点击"添加"生成新的Profile文件，下载后按[手动配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)替换profile文件。

8. 在工程中entry模块的module.json5文件中添加"ohos.permission.MANAGE_SCREEN_TIME_GUARD"权限，如下所示：

   ```JSON5
   "requestPermissions": [{
     "name": "ohos.permission.MANAGE_SCREEN_TIME_GUARD"
   }]
   ```

