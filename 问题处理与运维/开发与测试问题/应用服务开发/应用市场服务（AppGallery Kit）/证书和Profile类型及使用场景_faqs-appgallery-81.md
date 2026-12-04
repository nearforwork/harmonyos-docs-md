# 证书和Profile类型及使用场景

## 问题现象

编译HarmonyOS应用需要使用证书和Profile文件。证书和Profile有哪些类型？如何根据不同场景选择相应的证书和Profile类型？

## 背景知识

1. HarmonyOS软件包签名必须使用到证书和Profile文件，同时根据不同的安装方式，使用的证书和Profile类型也不同。
2. 根据不同的发布方式和设备类型，相应的证书和Profile类型也不同。通常Profile类型是根据证书类型不同做相应适配，证书类型和Profile类型是需要保持一致的。
3. 申请证书的通用步骤：
   * 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"证书、APP ID和Profile"。
   * 在左侧导航栏选择"证书、APP ID和Profile > 证书"，进入"证书"页面，点击"新增证书"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/bCZZzWRYRCqQTXajhZJ3Zw/zh-cn_image_0000002628554532.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=B825096EEE4F189AD4CECA1AAE1F78E7DD286C1BF68CD7D53A3B88741AFFFA90 "点击放大")

   * 在弹出的"新增证书"窗口选择证书类型，填写要申请的证书信息，点击"提交"。
4. 申请Profile的通用步骤：
   * 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)，选择"证书、APP ID和Profile"。
   * 在左侧导航栏选择"证书、APP ID和Profile > Profile"，进入"Profile"页面，点击右上角"添加"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/oJdY_2rOSMmihX8JE3AHMQ/zh-cn_image_0000002658913851.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=52A69DF212737EC58AFC4C85CEEF54A23A385AD55A6A5BA1A0CDD4A07D952C1D "点击放大")

   * 在"添加Profile"页面，选择证书，根据证书类型选择Profile类型，填写应用名称、Profile名称等必填信息。

## 解决方案

按照安装方式，设备类型，账号类型，应用类型，上架类型等多个维度来阐述证书和Profile的类型和使用场景：

1. 调试证书和调试Profile。 **适用场景**：本地调试应用。

   * 本地通过HDC命令即可安装的应用需要申请调试证书和调试Profile，登录HarmonyOS 开发者中心申请证书时，弹窗界面证书类型选择"调试证书"，如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/zBAHlXreTxWr4183zp0Cfg/zh-cn_image_0000002658793911.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C92FB4783CD43D2D3E402642BED6DE1D87584492062702A95D7631A518A173E)

   * 调试证书除了登录HarmonyOS 开发者中心手动申请，也可以通过DevEco Studio自动签名方式从HarmonyOS 开发者中心申请。详细操作可参考[自动签名](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-signing-auto)。申请成功也可登录HarmonyOS 开发者中心查看，证书名称以"auto_debug"开头：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/r8IrIuFeTmG52LkXAbY4qw/zh-cn_image_0000002628394642.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DAC60270CBB59DEBA8C6C28F536F919429F8AE24DF4A38C7CF4427694EDAB9E "点击放大")
   * [申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)时，对应的证书类型选择"调试"。

   > 注意
   >
   > 每个账号最多可申请3个调试证书。
   >
   > 一个应用最多可申请100个Profile文件。
2. 发布证书和发布Profile。

   **适用场景** ：上架应用市场。包括正式上架，非公开发布，公开测试，邀请测试等。
   * HarmonyOS应用上架应用市场必须申请发布证书和发布Profile，登录HarmonyOS 开发者中心申请证书时，弹窗界面证书类型选择"发布证书"，如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/BgLDrEwJRQieiO-0HwX-kA/zh-cn_image_0000002628554534.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=0731D25DBCCD12017D9E3A1BBC0BCAC0C94543ED58EB0FD91FFBD04B3276D6BA)

   * [申请发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)时，对应的证书类型选择"发布"；[申请指定设备发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-internaltest-profile-0000002283260129)时，对应的证书类型也选择"发布"。

   > 注意
   >
   > 每个账号最多可申请3个发布证书。
   >
   > 一个应用最多可申请100个Profile文件。
3. In-house发布证书和In-house发布Profile。

   **适用场景** ：[发布In-house应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-inhouse-0000002281532696)。适用于在企业内部网络环境中分发专属应用给内部员工的场景，In-house应用不适合在任何公开渠道发布。
   * In-house应用打包需要申请In-house发布证书，登录HarmonyOS 开发者中心申请证书时，弹窗界面证书类型选择"In-house发布证书"，如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/NPXzPVC9ThyCgjyq3d09iw/zh-cn_image_0000002658913853.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=673F392C88279A38B5D11364AD3D0B0D2FE5425D8D2BEEFFA18C006C2AFD271E)

   * [申请In-house发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-inhouse-profile-0000002283340021)时，对应的证书类型选择"In-house发布"；[申请指定设备发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-internaltest-profile-0000002283260129)时，对应的证书类型也选择"In-house发布"。

   > 注意
   >
   > In-house受限开放。使用In-house发布前，需要分别完成账号和应用权限申请，详情参考发布In-house应用[准备工作。](https://developer.huawei.com/consumer/cn/doc/app/agc-help-inhouse-0000002281532696#section6267104872410)
   >
   > 每个账号仅可申请1个In-house发布证书。
4. 二进制证书。

   **适用场景** ：涉及二进制程序，需使用华为颁发的二进制证书签名，才能在PC上正常运行。
   * 二进制程序需使用华为颁发的二进制证书签名，登录HarmonyOS 开发者中心申请证书时，弹窗界面证书类型选择"二进制证书"，如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/VE7EfvAiSq-Xry2iVvD3lg/zh-cn_image_0000002658793913.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=254E9ADDC71FE74F03FAD4F5DA40141FBFE6CBAB3FC811B8FA691992682E32D8)

   > 注意
   >
   > 二进制证书目前为受限开放，如需体验可[申请开通权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-binary-cert-0000002408063605#section149371737114211)。
   >
   > 二进制证书仅支持企业开发者使用，且每个账号最多可申请3个二进制证书。
5. 企业MDM应用发布证书和企业MDM应用发布Profile。

   **适用场景** ：发布企业MDM应用。
   * 发布企业MDM应用时，需要使用企业MDM应用发布证书和企业MDM应用发布Profile手动签名后，才能编译构建正式发布包。登录HarmonyOS 开发者中心申请证书时，弹窗界面证书类型选择"企业MDM应用发布证书"，如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/kkdxwiNIQbuJxHJyZrcWsQ/zh-cn_image_0000002628394644.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABB82C1FE06C1D02A9B131766270ED03C9B1F8657870CE750D41C69354712298)

   * [申请企业MDM应用发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-enterprise-mdm-profile-0000002248341094)时，对应的证书类型选择"企业MDM应用发布"。

   > 注意
   >
   > 企业MDM应用发布证书受限开放，需要满足[申请开通条件。](https://developer.huawei.com/consumer/cn/doc/app/agc-help-enterprise-mdm-cert-0000002283256801#section55531120183018)
   >
   > 每个账号最多申请1个企业MDM应用发布证书。
   >
   > 申请Profile类型选择"企业MDM应用发布"时，证书类型只能选择"企业MDM应用发布"。

## 常见FAQ

Q：In-house账号能否申请调试证书，进行本地HDC命令安装测试？

A：In-house账号可以申请"调试证书"和"调试Profile"构建软件包本地HDC命令安装，也可以申请"In-house发布证书"和"指定设备发布Profile"，构建的软件包也可以本地HDC命令安装。

