# 自定义比例分阶段发布（7天内自动更新）

**相对旧版分阶段发布，分阶段发布（7天内自动更新）具备以下全新能力：**

* 具备7天内按固定百分比覆盖用户的自动更新能力，百分比覆盖进程支持提速直至全网发布。
* 发布过程中所有用户主动下载均为新版本，旧版本用户也可以通过应用市场搜索下载新版本。
* 可实现指定用户的版本更新：先暂停分阶段发布，然后把AppGallery详情页链接通过应用内弹窗发给指定用户，引导用户更新到最新版本。
* 支持通过Publishing API进行分阶段发布的设置（仅支持默认分阶段比例，不支持自定义比例设置），详见[更新分阶段发布](https://developer.huawei.com/consumer/cn/doc/app/agc-help-publish-api-phased-release-0000002271000625)。
* 您可以选择让应用审核通过后立即上架，也可以指定一个特定时间上架（和全网发布指定时间上架一致）。

**注意**：在新分阶段发布版本上架成功后，即覆盖了全网在架包，应用内检查更新的接口需要做适配调整。

* 被百分比覆盖的用户，仍然可以使用[AppGallery Kit的检查更新接口](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-update)在应用内弹框引导更新，不受影响。


* 未被百分比覆盖的低版本用户，无法通过AppGallery Kit检查全网在架包的更新，但您可以在应用内弹框，引导这些用户升级到新的分阶段版本，具体操作请参见[应用市场详情页展示](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appgallery-productview-loadproduct)。

在当前上架版本为全网发布时，您可以采用分阶段发布（7天内自动更新）的方式进行应用升级。采用此方式发布，您可以按照1%、2%、5%、10%、20%、50%、100%的比例向已在应用市场开启自动更新应用的用户发布更新的版本；或者自定义分发比例，第1天必须大于0，第7天必须100%，参数必须单调递增。通过阶段性的版本更新，您可以快速获取用户对新版本的反馈意见，降低该版本出现问题的风险。

|阶段性发布天数|使用者百分比|
|:------|:-----|
|1|1%|
|2|2%|
|3|5%|
|4|10%|
|5|20%|
|6|50%|
|7|100%|

分阶段发布版本上架后，用户在客户端的体验如下：

* 百分比覆盖范围内、已开启自动更新应用的用户的应用会被自动更新。
* 所有用户都可以在应用市场主动搜索并下载分阶段发布版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/pJTdfGAQTBOm9yCp5_shwA/zh-cn_image_0000002719089432.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=885B447E7F5FA106F5D880FF9CD47775AA4E59834CF9F2F79FDAEE3628ED7B69)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/sTRr7SmSSxS5eawMC8hPxQ/zh-cn_image_0000002718929510.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC5C1511AB15DC72AEF026340F6509B14D2FADC82791C6ACACB3D82B69943548 "点击放大")

## 前提条件

* 分阶段发布的应用必须存在全网在架的版本。
* 分阶段发布（7天内自动更新）仅支持如下设备类型：
  * 手机
  * 平板
  * PC/2in1
  * 智慧屏
  * 运动手表
  * 智能手表

## 提交分阶段发布申请

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，左上角点击"应用管理"。
2. 在左上角选择待升级应用或者元服务，进入应用详情页面。
3. 选择应用上架 > 版本信息"，在页面右上角点击"升级"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/_RtqKZ1MS_KO445Pw5QpXA/zh-cn_image_0000002767899627.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD57B4963D6671A194FAAFE5C28179DD4CCAB50455CAD6A579952F4D0BC07EA "点击放大")

4. 左侧导航栏新增"新版本-准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/WOIgmGXAQnGlLWLuOTpIxQ/zh-cn_image_0000002768019473.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C404F62E1988C7479C8270EFEDF8D9C830A694F301364BC1F25ABD0602787371 "点击放大")

5. 如需修改应用信息，点击左侧导航栏"应用信息"或者右侧"应用信息"进行编辑，完成后点击"下一步"，将再次跳转至"新版本-准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/l_aY_hxSTAq0UwvILSfKcg/zh-cn_image_0000002738540116.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=195361E1CC31B650D0CDF934344C81B019FF30065463AA615519F477ABD17140 "点击放大")

6. 在"软件版本"区域点击"去选择"，在弹出的窗口中上传或者选取软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/lAjOFWaHRRKfGq31nRezCw/zh-cn_image_0000002738380250.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9907053DAC26D72323188239E2A4112B804A251085813E8BAFB6211C86ED2D70 "点击放大")

   * 如需更新软件包，您可以点击"上传"，上传本地软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/T_76u2pfR1ObX5XPzZKSzA/zh-cn_image_0000002738380900.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=315DE62749443B7431ECBB57FBBA8783B3943BDA087A6CE0E1ED1720DA292F38)

   * 若无需更新软件包，您可以直接在软件包列表中选择，点击"选取"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/JKHbn5j2Qfi_DGCvbQ1Jbw/zh-cn_image_0000002738541248.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=11E5E8EC2B4261579FE5A4162E251C9F6C1A6BF08C3302AD3061933CD3C5FC49)

7. 在"发布类型"区域下设置相关参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/rYe3yIQnQfahtuIRkrj_iQ/zh-cn_image_0000002735641566.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3F43FC1814043DA117885FBA6518F1E75B65724EC3C2D83C199F2E951F11A4C)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/pslrDIt-RASsEp9-dx7srA/zh-cn_image_0000002735481990.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0141CE6F4005990BA7DD03C4172F2A57777ECD7753EFF25639F80626BCD216ED)

   |参数|说明|
   |:------|:--------------------------------------------------------------------------------------|
   |发布类型|选择"分阶段发布（7天内自动更新）"。|
   |分阶段发布比例|填写7天中对应用市场用户发布的比例，默认为1%、2%、5%、10%、20%、50%、100%。 可以修改为自定义比例，第1天必须大于0，第7天必须100%，参数必须单调递增。|
   |分阶段发布说明|填写您本次分阶段发布的备注信息，如发布特性等，要求1-500字符。 此说明不对用户或华为审核人员展示，仅展示在版本信息页面，供您自己参考。|

8. 完善其他相关信息后，点击"提交审核"，确认版本号无误后点击"确认"。提交成功后，应用版本状态更新为"正在审核"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/29AaBQOoQUSus6svq_G_tQ/zh-cn_image_0000002767899651.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AD2BC6094053CC5CB614666DF8355068F4C2385DD8D91DB3590FF78B6717739 "点击放大")

## 设置上架时间

您可以选择让应用审核通过后立即上架，也可以指定一个特定时间上架。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，左上角点击"应用管理"。
2. 左上角选择要发布的应用。
3. 左侧导航选择"应用上架 > 版本信息"下待发布的版本。
4. 进入"上架"区域，设置上架时间。 指定时间：选择时为您的本地时间，设置完成后，系统将自动转换成UTC标准时间，并显示在时间框后。

   > 说明
   >
   > 如果后续需要在指定时间前上架，可以[手动发布待上架应用](#section0726113812279)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/TKO7eFkdTaKyDPw0_LajHQ/zh-cn_image_0000002718929516.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB9F4DBF04419B7AE62540B60172AA2E258A6E44CE5EF1106E45C01DDEF84C01)

## 手动发布待上架应用

如果您之前设置指定时间上架，审核通过后，您又想在设定时间之前上架，则可以手动发布上架。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，左上角点击"应用管理"。
2. 左上角选择要发布的应用。
3. 左侧导航选择"应用上架 > 版本信息"下待发布的版本。
4. 点击右上角的"手动发布"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/rKA30uwgQkGGLxIqBsD4EQ/zh-cn_image_0000002733250048.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=368A3A25C1F4D1BFD396CBFF44C87E6B51483DABC7DD2644921E964B6850693B)

5. 点击"确认"。 手动发布一般在几分钟内生效。

## 分阶段发布（7天内自动更新）申请审核通过

分阶段发布（7天内自动更新）审核通过并上架生效后：

* 原有的在架版本会立即下架。
* 左侧导航栏的"版本信息"变更为"已上架"状态。
* "版本信息"页面右上角显示"[向所有用户发布](#section1599758104316)"、"[暂停分阶段发布](#section891645219919)"、"[下架分阶段发布版本](#section65201527144517)"和"[升级](#section29124512519)"按钮。
* "版本信息"页面的"发布类型"区域显示"分阶段发布中"状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/89eKDY_-TB6H-YoQ_KAV3w/zh-cn_image_0000002768019517.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=48790CACD88A3FBC1C61BA437BD73932AF514F2A8FA8740B2DBAC6F511C20732)

## 分阶段发布（7天内自动更新）自动更新

分阶段发布中，该应用会在7天的时间内每24小时按一定比例（默认为1%、2%、5%、10%、20%、50%、100%）向已在应用市场开启自动更新应用的用户发布更新的版本。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/zqk790LdTg2VaiTGyX9Img/zh-cn_image_0000002718929506.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E2CC49FFDC80CF9FB50F6CB2277293F2B5ADD4015A3C9E8EE76D1BCC22D0718)

## 分阶段发布（7天内自动更新）加速更新

当您觉得分阶段发布速度较慢，您可以使用加速更新的功能。若分阶段发布为暂停状态，则不支持加速更新。

1. 分阶段发布审核通过后，在版本信息页面发布类型处可以看到"加速更新"按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/bJbqpwlcTbGoPgBc-AvUow/zh-cn_image_0000002733251042.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4520C69A6588C07A1D947177D3B03A04CACC05C01ABD560A6857EB588FBEB99)

2. 点击"加速更新"，弹出确认提示框。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/hbReLOeZS4aeFqhBelAXqw/zh-cn_image_0000002748529345.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB8A5053694280EA2087BE3E8E7738502D81800062A16A61E83EAFDC1E2B751F)

3. 点击"确认"，分阶段发布进度由1%直接跳到2%。同时，分阶段发布历史记录增加一条记录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/o09DWrm1RVqp5ZVA8cfwGQ/zh-cn_image_0000002775076115.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BBA53997C81349F177FCE854E2DBF80D73B76AB0169DB95251E98BF7D40A5E9)

4. 若加速更新到100%，"加速更新"按钮置灰。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/l1llAFWvQOCEp3sOokvqWQ/zh-cn_image_0000002748529333.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=390707CDF8CCD448D822D2C804B2D45E6DC7DB058E8CD76931424BDA86640206)

## 向所有用户发布

在分阶段发布生效期间，您可以执行如下操作向所有用户发布，即将分阶段版本转为全网版本：

1. 在"版本信息"页面右上角，点击"向所有用户发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/3ULqhkDVS8KQh3XaXKTTzQ/zh-cn_image_0000002762811403.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=1574E8AD211E82E1956989DA9EAAE65B372DEE028E968B6B866B83F2A1EC2805)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/EqzR5OsUQHGGIsmc074oYQ/zh-cn_image_0000002762971443.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3401A654830B82F13E79DE0404FD1E9DE5175243FB63428A9B85D960A903F79F)
> 说明
>
> * 向所有用户发布的申请无需人工审核。
> * 向所有用户发布后，应用市场会立即向所有开启自动更新应用的用户自动更新新版本。

## 暂停分阶段发布

在分阶段发布生效期间，您可以执行如下操作暂停分阶段发布：

1. 在"版本信息"页面右上角，点击"暂停分阶段发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/HWxDukuxQZKE1uBuq0LmaQ/zh-cn_image_0000002738540160.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5D6BA122BD97AAA5C9ACE3D86621D2EE9DFF992334F7F32FC6645052E2E083C)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/ct6aUdvwQHKrNoD0LqeC1A/zh-cn_image_0000002762971645.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE729FB942AE2FB508E3938E84353B13F8F9E59E4DFC8F9763E539EC5532195F)
> 说明
>
> * 暂停分阶段发布的申请无需人工审核。
> * 暂停分阶段发布后，系统不再扩大发布比例。已命中用户待更新列表中缓存的分阶段任务（因网络条件未达自动更新要求），仍将在闲时完成更新。
> * 最多累计暂停分阶段发布30天，第31天会自动恢复分阶段发布。

## 恢复分阶段发布

暂停分阶段发布后，您可以执行如下操作恢复分阶段发布：

1. 在"版本信息"页面右上角，点击"恢复分阶段发布"。
2. 在弹出的对话框中修改参数后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/qr-kGbzkRguqn-2M7pH5Kg/zh-cn_image_0000002762817165.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=56A5807DC8EF8E684736EF2D783AD279C5F623847B04D85C043FC721BCCE9515)

|恢复分阶段发布参数|说明|
|:--------|:--------------------------------------------------------------------|
|分阶段发布说明|填写您本次分阶段发布的备注信息，如发布特性等，要求1-500字符。 此说明不对用户或华为审核人员展示，仅展示在版本信息页面，供您自己参考。|

> 说明
>
> * 恢复分阶段发布的申请无需人工审核。
> * 恢复分阶段发布后，应用市场会向百分比覆盖范围内开启自动更新应用的用户自动更新版本。

## 设置进度

分阶段发布后，您可以执行如下操作修改分阶段的分发比例：

1. 在"版本信息"页面右上角，点击"设置进度"。
2. 在弹出的对话框中修改参数后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/P4jXoDdXS1StuMJz6gDQJw/zh-cn_image_0000002762975389.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EFD06D5069262849E249FC97E1E238D4C5ACDD6B6265EEC1DFBF1EC87452562)

|设置进度参数|说明|
|:------|:-----------------------------------------------------------------------------------------------------------------------------|
|分阶段发布比例|填写7天中对应用市场用户发布的比例，默认为1%、2%、5%、10%、20%、50%、100%。 可以修改为自定义比例，第1天必须大于0，第7天必须100%，参数必须单调递增。 不能修改已到时间的天份的比例，当前为第N天，只能修改第N+1到第6天的比例。|

> 说明
>
> * 设置进度的申请无需人工审核。
> * 设置进度后，应用市场会向百分比覆盖范围内开启自动更新应用的用户自动更新版本。

## 升级分阶段发布版本

分阶段发布中，您可以点击右上角的"升级"，发布一个新的分阶段版本或全网版本。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/J0RifpU5TFOmeRp7jlgmWg/zh-cn_image_0000002762815207.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9B3EBE8268A4B564F3D34D3E6DFC081BC71753833FE2E107EDC0BDC0568D61E)

## 下架分阶段发布版本

在分阶段发布生效期间，您可以执行如下操作申请版本下架：

1. 在"版本信息"页面右上角 点击"申请下架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/yCNZXoZuTAOov-TWetfr-A/zh-cn_image_0000002733415518.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D8BFEB7D52A381AA6C2410C71DA006336E970BC61DEE8F17ADDD696D1ABE7F9)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/-PoUX48fTEiiODOnjW6OlQ/zh-cn_image_0000002762974515.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E38A5CD1AF2D2E72145C29203D0FE939FECF62A708983BC1690E4E8C2F08079D)
2. 认真阅读弹出的提示框内容后，填写下架原因，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/2_MwDocLTZaeSgBc_Hl7ig/zh-cn_image_0000002748609417.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=62FCC0F8AFF77F900F128E406BCC033AB496A03F3FE920A84AF65F913587B232)

> 说明
>
> * 申请下架的申请需人工审核。
> * 下架后，任何用户均无法在华为应用市场搜索到该应用。

## 查看分阶段发布历史操作记录

您可以在"发布类型"区域下查看"分阶段发布历史记录"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/MvZFhbOTSHKmjYnErUxB6g/zh-cn_image_0000002748529337.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=509EA6A77B616CF27B12694674D2953BF6BB0E08D2AEB64B7782F2E3A17A4907)

## 回退分阶段发布版本

分阶段发布过程中的版本暂不支持回退功能。

若您在发布过程中遇到版本问题，建议采取以下两种方式处理：

* 下架后重新上架：申请将当前问题版本下架，随后提交并上架一个新版本。
* 发布新分阶段版本：直接点击"升级"，发布一个新的分阶段版本。提交新版本后，您可以申请[审核加急](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-push-0000002312626049#section1043320011101)以加快发布流程。

从用户体验的角度出发，版本回退无法修复已受影响用户的实际问题，反而可能导致用户本地安装版本与线上版本不一致，引发舆情或误解。因此，我们建议您聚焦于发布新版本，确保所有用户能够升级至最新稳定版，从而从根本上解决问题。

