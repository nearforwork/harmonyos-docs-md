# 测试版本转正式版本

公开测试版本在经过充分测试后，若已达到正式发布的标准，您可以直接将该版本推进为正式版本。推进版本会自动上架，无需重复提交华为审核。

## 约束限制

* 只有公开测试阶段的版本，才支持推进为正式版本。
* 公开测试版本必须处于"正在测试"状态。
* 公开测试版本选择的软件包使用场景必须是"测试和正式上架"。
* 公开测试版本的VersionCode必须大于当前在架的正式版本的VersionCode。
* 当前应用不能有处于"待上架"或"待审核"状态的正式版本。
* 公开测试版本发布国家必须包含中国大陆地区。
* 同时有分阶段发布版本和全网版本在架时，不支持推进版本。
* 公开测试版本转正式版本后，不再受设置的下载安装人数上限的约束。

## 测试版本推进为全网版本

1. 在左侧导航栏选择"应用测试/元服务测试 > 测试版本列表"，进入"测试版本列表"页面。
2. 找到需要推进的公开测试版本，点击"操作 "列的"推进版本"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Hk2wVwFfRZ2eE2ZNSj9wzg/zh-cn_image_0000002743406378.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E473E2E2C8639950365E70B8EBBBA6138BD7A015D0549CB459074A8B759EC8E5 "点击放大")

3. 在弹出的"推进版本"窗口，发布类型选择"全网发布"，"上架时间"选择"审核通过立即上架"或者"指定时间"，点击"确认"。 指定时间是您的本地时间。在您设置时间之后，系统会自动转换成UTC标准时间并显示在后面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/cAsRcVfsTxauwYrL8aKtWw/zh-cn_image_0000002748609037.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=55CBEA6FA86C5F4772EA32357ADAC45F3C0183E305B578082A212BBDE4D97C40)

4. 测试版本转为全网版本，并处于"正在审核"状态。您可前往"应用上架 > 版本信息"页面查看。 等待大约几分钟后，全网版本状态将自动变为"已上架"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/mBv9tMfJTb2L2iTtPK7LCg/zh-cn_image_0000002763345503.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B425CEB79500BC43798C3C4D6F11D8BAF649341E940933D0D9D3C7493B3710D "点击放大")

## 测试版本推进为分阶段发布版本

若应用当前存在全网在架版本，且您的公开测试的VersionCode大于等于在架版本的VersionCode，则支持将公开测试版本推进为分阶段发布版本。

1. 在左侧导航栏选择"应用测试/元服务测试 > 测试版本列表"，进入"测试版本列表"页面。
2. 找到需要推进的公开测试版本，点击"操作 "列的"推进版本"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/gmtju7ruRD2WqHRaGd2cJw/zh-cn_image_0000002772925705.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0F34B4F76FFC187E11C011A33E06FA8D0149E3CCB0B324150751D2710B79EC7 "点击放大")

3. 在弹出的"推进版本"窗口，填写发布信息后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/1-XpgqEKTDiLTjkuSzmyHA/zh-cn_image_0000002718929138.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E98AEE67E4B6A3A567867B4EDEF74703E44EDB9A70B8041AF5B5845B431A83E)

   |参数|说明|
   |:------|:--------------------------------------------------------------------|
   |发布类型|选择"分阶段发布（7天内自动更新）"。|
   |分阶段发布说明|填写您本次分阶段发布的备注信息，如发布特性等，要求1-500字符。 此说明不对用户或华为审核人员展示，仅展示在版本信息页面，供您自己参考。|
   |上架时间|支持选择"审核通过立即上架"或"指定时间"。 指定时间：此处选择的为本地时间，如果您的应用被审核通过，则会在您设定的时间自动进行上架。|

4. 测试版本转为分阶段发布版本，并处于"正在等待审核"状态。您可前往"应用上架 > 版本信息"页面查看。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/6fa1ZmMjSi6d1sCG4bYb7w/zh-cn_image_0000002733629546.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=875225C3A26A35F57A4509CCD70AB0EF861B9F5B0B191A170239C5A31C02CD47)

   若上架时间选择"审核通过立即上架"，审核通过后，分阶段发布版本状态将自动变为"已上架（分阶段）"。

   若上架时间选择"指定时间"，审核通过后，当前本地时间未到设定"指定时间"，分阶段发布版本状态将自动变为"待上架"；当前本地时间已到设定"指定时间"，分阶段发布版本状态将自动变为"已上架（分阶段）"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/bKJBFuUQSUi3m-oLk6CJ7A/zh-cn_image_0000002763345673.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=424FB8A63391D76A39816DA1C522EC394C3C662900811A9F51966B18B9D9C6B1)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/r_HQ-IVjTLeHnplJURpcaA/zh-cn_image_0000002733626312.png?HW-CC-KV=V1&HW-CC-Date=20261030T095630Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B7A4A0AE586C3D621A066A5E91EA006A5DF427B70ED721CE0D758D56101E20B)

