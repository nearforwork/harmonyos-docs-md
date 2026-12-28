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
* 所有用户都可以在应用市场主动搜索并下载分阶段发布版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/pJTdfGAQTBOm9yCp5_shwA/zh-cn_image_0000002719089432.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2337D01F5C8BB39955711E57623E9B5624599F44B3D79E6FB4EAAAF57043650)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/sTRr7SmSSxS5eawMC8hPxQ/zh-cn_image_0000002718929510.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=259597FA7248EAF2193D9D19C88B584DF0B70BC929C44AA7D8BE9865D75A0EBC "点击放大")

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
3. 选择应用上架 > 版本信息"，在页面右上角点击"升级"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/_RtqKZ1MS_KO445Pw5QpXA/zh-cn_image_0000002767899627.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C32517F10ACAD211ECE5BD6A08CB6AD01AFB4721C6880BE5802F483B3F742F64 "点击放大")

4. 左侧导航栏新增"新版本-准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/WOIgmGXAQnGlLWLuOTpIxQ/zh-cn_image_0000002768019473.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0051D000CB941DCE9E0A4DF611304E79D438251844CA4062F0717DC4DD090F0F "点击放大")

5. 如需修改应用信息，点击左侧导航栏"应用信息"或者右侧"应用信息"进行编辑，完成后点击"下一步"，将再次跳转至"新版本-准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/l_aY_hxSTAq0UwvILSfKcg/zh-cn_image_0000002738540116.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB7291DAC9FBBD86D54CF90B30C7882CEEEA86D017B5DE965F4DC9625EBE4A08 "点击放大")

6. 在"软件版本"区域点击"去选择"，在弹出的窗口中上传或者选取软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/lAjOFWaHRRKfGq31nRezCw/zh-cn_image_0000002738380250.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4539B6E256EAE0F57C6D8E5690741A3F904ABC2E64678EE23980CD62EAF10DB "点击放大")

   * 如需更新软件包，您可以点击"上传"，上传本地软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/T_76u2pfR1ObX5XPzZKSzA/zh-cn_image_0000002738380900.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=723BA91DA73C9B83E46338E10BAE769257DEC0C110C1F413C5CF9034F80DDBBC)

   * 若无需更新软件包，您可以直接在软件包列表中选择，点击"选取"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/JKHbn5j2Qfi_DGCvbQ1Jbw/zh-cn_image_0000002738541248.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C762E95CF9DBA1E6DDEDA2CA5E416B71B0763EBDDAA919B054F7BB3AFB6A993)

7. 在"发布类型"区域下设置相关参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/rYe3yIQnQfahtuIRkrj_iQ/zh-cn_image_0000002735641566.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=9953074C11925A54ED53444763399F76A5F8A3FA2F3C6566E4A08EE2D1BC0A8A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/pslrDIt-RASsEp9-dx7srA/zh-cn_image_0000002735481990.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=19AFE56691E5A47E28E10F023173378E57D16DD137B291F338DBFDABAF5AC4BB)

   |参数|说明|
   |:------|:--------------------------------------------------------------------------------------|
   |发布类型|选择"分阶段发布（7天内自动更新）"。|
   |分阶段发布比例|填写7天中对应用市场用户发布的比例，默认为1%、2%、5%、10%、20%、50%、100%。 可以修改为自定义比例，第1天必须大于0，第7天必须100%，参数必须单调递增。|
   |分阶段发布说明|填写您本次分阶段发布的备注信息，如发布特性等，要求1-500字符。 此说明不对用户或华为审核人员展示，仅展示在版本信息页面，供您自己参考。|

8. 完善其他相关信息后，点击"提交审核"，确认版本号无误后点击"确认"。提交成功后，应用版本状态更新为"正在审核"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/29AaBQOoQUSus6svq_G_tQ/zh-cn_image_0000002767899651.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F448DA1E2AAB6CDEDF19E788E7F6CC0C006A2F05FA16998D97B7F9A3189B7860 "点击放大")

## 设置上架时间

您可以选择让应用审核通过后立即上架，也可以指定一个特定时间上架。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，左上角点击"应用管理"。
2. 左上角选择要发布的应用。
3. 左侧导航选择"应用上架 > 版本信息"下待发布的版本。
4. 进入"上架"区域，设置上架时间。 指定时间：选择时为您的本地时间，设置完成后，系统将自动转换成UTC标准时间，并显示在时间框后。

   > 说明
   >
   > 如果后续需要在指定时间前上架，可以[手动发布待上架应用](#section0726113812279)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/TKO7eFkdTaKyDPw0_LajHQ/zh-cn_image_0000002718929516.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9DABFFFC252DC06C442F4D49A89A79A43173F69102F95CCB3D14065E382E14E)

## 手动发布待上架应用

如果您之前设置指定时间上架，审核通过后，您又想在设定时间之前上架，则可以手动发布上架。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，左上角点击"应用管理"。
2. 左上角选择要发布的应用。
3. 左侧导航选择"应用上架 > 版本信息"下待发布的版本。
4. 点击右上角的"手动发布"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/rKA30uwgQkGGLxIqBsD4EQ/zh-cn_image_0000002733250048.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4183A2DB5CF342804D6D37AE774233C9A96531C051EF309D1A39B737E5C737D)

5. 点击"确认"。 手动发布一般在几分钟内生效。

## 分阶段发布（7天内自动更新）申请审核通过

分阶段发布（7天内自动更新）审核通过并上架生效后：

* 原有的在架版本会立即下架。
* 左侧导航栏的"版本信息"变更为"已上架"状态。
* "版本信息"页面右上角显示"[向所有用户发布](#section1599758104316)"、"[暂停分阶段发布](#section891645219919)"、"[下架分阶段发布版本](#section65201527144517)"和"[升级](#section29124512519)"按钮。
* "版本信息"页面的"发布类型"区域显示"分阶段发布中"状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/89eKDY_-TB6H-YoQ_KAV3w/zh-cn_image_0000002768019517.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=27F1052DB8E20350B7A420BD9925C773F33A6E8FE72822E69415E4368044C56E)

## 分阶段发布（7天内自动更新）自动更新

分阶段发布中，该应用会在7天的时间内每24小时按一定比例（默认为1%、2%、5%、10%、20%、50%、100%）向已在应用市场开启自动更新应用的用户发布更新的版本。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/zqk790LdTg2VaiTGyX9Img/zh-cn_image_0000002718929506.jpg?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DD4B7879AF8779116172237FA85CEA2111B3A62F8E1BAAEE883EC3ABA7626CD)

## 分阶段发布（7天内自动更新）加速更新

当您觉得分阶段发布速度较慢，您可以使用加速更新的功能。若分阶段发布为暂停状态，则不支持加速更新。

1. 分阶段发布审核通过后，在版本信息页面发布类型处可以看到"加速更新"按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/bJbqpwlcTbGoPgBc-AvUow/zh-cn_image_0000002733251042.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=43EE5FE5641E09480CAE685F6DFD762E50739F985FF2CB6110A603F12A6DB349)

2. 点击"加速更新"，弹出确认提示框。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/hbReLOeZS4aeFqhBelAXqw/zh-cn_image_0000002748529345.jpg?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBF436C7B9D1CAF45EEE64A88EB6D1283688B2B242AF2F5675177EEC6CDBE290)

3. 点击"确认"，分阶段发布进度由1%直接跳到2%。同时，分阶段发布历史记录增加一条记录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/o09DWrm1RVqp5ZVA8cfwGQ/zh-cn_image_0000002775076115.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5D2F927560ED60B170C1F656C35EFAC80B8FE11964EF06CF0AD0939DA7B6489)

4. 若加速更新到100%，"加速更新"按钮置灰。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/l1llAFWvQOCEp3sOokvqWQ/zh-cn_image_0000002748529333.jpg?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A52496F2D9BFA1563E4B5F00F1CBDF99F19737CB7C5EF4304EEBA8EA37D28801)

## 向所有用户发布

在分阶段发布生效期间，您可以执行如下操作向所有用户发布，即将分阶段版本转为全网版本：

1. 在"版本信息"页面右上角，点击"向所有用户发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/3ULqhkDVS8KQh3XaXKTTzQ/zh-cn_image_0000002762811403.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=357F51B9D2E1C9ADB504E248DF33C16D31275C78C860C5C96E00C985899326CF)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/EqzR5OsUQHGGIsmc074oYQ/zh-cn_image_0000002762971443.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=487896A56AC7149B4B3A164551BE79B8B1713F5A30D4765F020821EE0ED89BA5)
> 说明
>
> * 向所有用户发布的申请无需人工审核。
> * 向所有用户发布后，应用市场会立即向所有开启自动更新应用的用户自动更新新版本。

## 暂停分阶段发布

在分阶段发布生效期间，您可以执行如下操作暂停分阶段发布：

1. 在"版本信息"页面右上角，点击"暂停分阶段发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/HWxDukuxQZKE1uBuq0LmaQ/zh-cn_image_0000002738540160.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A7D49F9DA0D063970ADC6B5AFDB5BCBBEB88DF2547D6BE883C868A988828D70)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/ct6aUdvwQHKrNoD0LqeC1A/zh-cn_image_0000002762971645.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB785C136851D9E84AA6BEE33AE78BE07D4D2352215DF79B5B84BC4B4E505696)
> 说明
>
> * 暂停分阶段发布的申请无需人工审核。
> * 暂停分阶段发布后，系统不再扩大发布比例。已命中用户待更新列表中缓存的分阶段任务（因网络条件未达自动更新要求），仍将在闲时完成更新。
> * 最多累计暂停分阶段发布30天，第31天会自动恢复分阶段发布。

## 恢复分阶段发布

暂停分阶段发布后，您可以执行如下操作恢复分阶段发布：

1. 在"版本信息"页面右上角，点击"恢复分阶段发布"。
2. 在弹出的对话框中修改参数后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/qr-kGbzkRguqn-2M7pH5Kg/zh-cn_image_0000002762817165.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D93A541B7F5DE210AE12FC50C846D6D9424C99BC5CD3DBDB4C1FD234FE3E9A3)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/P4jXoDdXS1StuMJz6gDQJw/zh-cn_image_0000002762975389.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=03167A7C20EDA3E4D6C6D75BA0497B81B243F8AB30D09B2354D795DDD70FFDA1)

|设置进度参数|说明|
|:------|:-----------------------------------------------------------------------------------------------------------------------------|
|分阶段发布比例|填写7天中对应用市场用户发布的比例，默认为1%、2%、5%、10%、20%、50%、100%。 可以修改为自定义比例，第1天必须大于0，第7天必须100%，参数必须单调递增。 不能修改已到时间的天份的比例，当前为第N天，只能修改第N+1到第6天的比例。|

> 说明
>
> * 设置进度的申请无需人工审核。
> * 设置进度后，应用市场会向百分比覆盖范围内开启自动更新应用的用户自动更新版本。

## 升级分阶段发布版本

分阶段发布中，您可以点击右上角的"升级"，发布一个新的分阶段版本或全网版本。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/J0RifpU5TFOmeRp7jlgmWg/zh-cn_image_0000002762815207.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=956684F42141B1D3E4946252B62D42FDD7E69472AE01D31C9253C15E3C8207F5)

## 下架分阶段发布版本

在分阶段发布生效期间，您可以执行如下操作申请版本下架：

1. 在"版本信息"页面右上角 点击"申请下架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/yCNZXoZuTAOov-TWetfr-A/zh-cn_image_0000002733415518.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C4EBB15AD451DCB4913B733515FC822BD6FC88442B915F9B5865FC6097D44E)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/-PoUX48fTEiiODOnjW6OlQ/zh-cn_image_0000002762974515.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA06216FFC4C65B295A863C1B8860BA95F0FF8B05269D6BA0FF5CA1657BB4E52)
2. 认真阅读弹出的提示框内容后，填写下架原因，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/2_MwDocLTZaeSgBc_Hl7ig/zh-cn_image_0000002748609417.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=905008091D79A386B380754A0AC99054E40A3E77A87EAC1E5927832D8BC49E51)

> 说明
>
> * 申请下架的申请需人工审核。
> * 下架后，任何用户均无法在华为应用市场搜索到该应用。

## 查看分阶段发布历史操作记录

您可以在"发布类型"区域下查看"分阶段发布历史记录"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/MvZFhbOTSHKmjYnErUxB6g/zh-cn_image_0000002748529337.png?HW-CC-KV=V1&HW-CC-Date=20261228T080030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5688E406091F3123E6031C997471EB3D7B5B5BFD9C3678954898D7271E56B8C)

## 回退分阶段发布版本

分阶段发布过程中的版本暂不支持回退功能。

若您在发布过程中遇到版本问题，建议采取以下两种方式处理：

* 下架后重新上架：申请将当前问题版本下架，随后提交并上架一个新版本。
* 发布新分阶段版本：直接点击"升级"，发布一个新的分阶段版本。提交新版本后，您可以申请[审核加急](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-push-0000002312626049#section1043320011101)以加快发布流程。

从用户体验的角度出发，版本回退无法修复已受影响用户的实际问题，反而可能导致用户本地安装版本与线上版本不一致，引发舆情或误解。因此，我们建议您聚焦于发布新版本，确保所有用户能够升级至最新稳定版，从而从根本上解决问题。

