# 配置公钥指纹

公钥指纹是应用签名证书（.cer文件）的摘要信息，用于校验应用的真实性。如您的应用当前集成的华为相关服务（如华为账号服务）依赖公钥指纹，您需要在应用调试或上架前将公钥指纹配置到HarmonyOS 开发者中心。
> 说明
>
> * 调试和发布使用的签名证书不同，因此调试和发布前请分别基于使用的证书配置相应的公钥指纹。
> * 当前"开发者管理 > ID、证书和Profile > APP ID > 应用详情"和"应用管理 > 基础信息 > 基本信息"页均支持配置公钥指纹，操作步骤基本一致，本文仅以在"应用管理 > 基础信息 > 基本信息"页操作为例。

## 添加公钥指纹

HarmonyOS 开发者中心可为签名证书自动生成对应的公钥摘要信息并计算出对应的SHA256指纹，您直接在HarmonyOS 开发者中心获取与配置即可。每个HarmonyOS应用/元服务最多支持添加50个公钥指纹。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选需要配置的应用/元服务，进入"基础信息 > 基本信息"页签。
3. 点击"SHA256证书/公钥指纹"后的"添加公钥指纹"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/v9X0yNe4To2zxz61z9nuSQ/zh-cn_image_0000002764136424.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7EC3CBF55D747E48EE0C8AF34FA7A06DBA1BB7B4B850ECD1827ECB83D28E479)

4. 在"添加SHA256公钥指纹"窗口，"添加方式"选择"选择指纹"，然后选择应用/元服务使用的证书对应的指纹，点击"确认"。 说明
   > * 调试阶段请选择应用/元服务使用的[调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)指纹，发布阶段请选择应用/元服务使用的[发布证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-cert-0000002283336729)指纹。
   > * 过期或废弃的证书不在此展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/UbO15WMHR7ameOjPE9XSbA/zh-cn_image_0000002764136422.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FAD3E5ABA6EB6AA2986BB7AEF6163ED2BBD4E10FA430CB2F2BB42D867E14A21)

5. 指纹添加成功后，将展示在"SHA256证书/公钥指纹"栏。 说明
   >
   > 指纹最迟在25小时后生效。如您急需指纹生效，请执行下一步操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/j6GUnUxETA-hunxHKUWHPQ/zh-cn_image_0000002793375045.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0397E093110F66E4904B2A1DD819A904B8200BD677203D01AE38D97C01F7FEA)
6. （可选）如果希望配置的公钥指纹快速生效，请在指纹成功配置10分钟后，通过改变应用/元服务工程"app.json5"文件中的"versionCode"字段的值触发指纹生效。例如，原先值为"1000000"，修改为"1000001"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/F9mYr_i6Rm6JM-WGPA2tkw/zh-cn_image_0000002763976518.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D7CDE5AFE5715B9DA98D93EB2467AF65DB1AD30CE652444BEA0977F455A2A51)

## （可选）删除公钥指纹

您可将不需要的指纹删除。
> 注意
>
> 删除指纹会导致需要对应用合法性进行校验的所有API调用失败，请谨慎操作。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选需要删除指纹的应用/元服务，进入"基础信息 > 基本信息"页签。
3. 找到"SHA256证书/公钥指纹"栏中需删除的公钥指纹，点击删除按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/zy5VPhB2TjyQW7a3wfm10Q/zh-cn_image_0000002764136420.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9CFF763D68CA340A6A0269B56ACA2A3B33C2CE61BC9987D094032547EFD2B21)

4. 弹出确认提示框，核对指纹信息无误后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/xQqHxb3hRpmrFiAQuriubg/zh-cn_image_0000002793455259.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8C39D661A3FEA8E1CA764BDF093D17ACBA0B10250E073C1C123FBB8936D20C6)

