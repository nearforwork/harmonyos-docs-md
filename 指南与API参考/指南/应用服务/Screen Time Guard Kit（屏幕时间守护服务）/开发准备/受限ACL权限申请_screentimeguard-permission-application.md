# 受限ACL权限申请

调用Screen Time Guard Kit相关能力之前，需要确保已获取ACL权限："ohos.permission.MANAGE_SCREEN_TIME_GUARD"，该权限允许应用调用屏幕时间守护相关接口，进行屏幕使用限制、应用访问控制、管控使用时间等操作。具体申请和配置过程如下。
> 说明
>
> 该权限申请入口目前仅对企业开发者开放，个人开发者不可见。

1. 在 [申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)和[发布Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)之前，需要[申请相应的ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。

2. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击"开发与服务"，在项目列表中找到对应的项目，并点击选择您需要申请ACL权限的应用。在"项目设置"页面，选择"ACL权限"页签，开始为应用申请ACL权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/plNDvbSrQ6ub9g0CylllAw/zh-cn_image_0000002838525059.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=97FA5A08C5F0FFDC200B37B868B73A9D81ECDE0BCBFB9942F96CD8370B5293E2)
3. 在核对注意事项后，在"未获取权限"区域中勾选"我已知晓"。在权限搜索框中输入"ohos.permission.MANAGE_SCREEN_TIME_GUARD"，查找并勾选权限，提交申请。

4. 根据实际业务需求填写使用场景并提交，审批时间为3个工作日。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/kjNzgGfWTbK0TRBr5wZvvg/zh-cn_image_0000002810525156.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF21AE86B4BE039E2A70CE0C8A1CD4384AD2808F128F47B567E3CB018F8160D6)
5. 权限申请通过后，在申请profile文件时，在"申请权限"栏选中"受限ACL权限（HarmonyOS API9及以上）"选项，点击"查看"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/jjWfU9U8STmioiIflpAlFQ/zh-cn_image_0000002838485089.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF61B847F6307A4FC5AB2898C2F64E7018539DCDFCC61D5EC50EDC118674A7C)
6. 在弹出的"选择受限ACL权限"窗口可以看到已申请的权限，勾选后点击确定。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/B1I5WGeWScKj_kZeSgxfyA/zh-cn_image_0000002810365162.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=630FB63D6E617D2C16869F792803308B34F490B63835A86BFC6B8A3E673CE7E4)
7. 选择权限后点击"添加"生成新的Profile文件，下载后按[手动配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)替换profile文件。

8. 在工程中entry模块的module.json5文件中添加"ohos.permission.MANAGE_SCREEN_TIME_GUARD"权限，如下所示：

   ```JSON5
   "requestPermissions": [{
     "name": "ohos.permission.MANAGE_SCREEN_TIME_GUARD"
   }]
   ```

