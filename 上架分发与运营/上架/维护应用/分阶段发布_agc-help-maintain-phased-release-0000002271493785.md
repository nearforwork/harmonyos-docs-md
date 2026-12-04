# 分阶段发布

> 注意
>
> 本文档所述功能即将下线，当前页面仅作历史存档。新功能请参考[《分阶段发布（7天内自动更新）》](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-phased-release-7day-0000002279615726)。

在当前上架版本为全网发布时，您可以采用分阶段发布的方式进行应用升级。采用分阶段发布，您可以先向一定比例的用户发布更新的版本，然后再逐步提升用户比例，最终实现全网发布。通过小范围的版本更新，您可以快速获取用户对新版本的反馈意见，降低全网发布后版本出现问题的风险。

## 前提条件

* 分阶段发布的应用/元服务必须存在全网在架的版本。
* 元服务仅支持在中国大陆地区进行分阶段发布。
* 分阶段发布支持的设备类型为：手机、平板、PC/2in1、智慧屏、运动手表、智能手表。

## 提交分阶段发布申请

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"。
2. 在应用列表选择待升级应用或者元服务，进入应用详情页面。


3. 选择"应用上架 > 版本信息"，在页面右上角点击"升级"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/KSzVDxZqQ-awNSJo83a6OQ/zh-cn_image_0000002765114303.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5BCBA9B4D6F548CCA2103C91BD0F528B39F7D9ED68A53C49F9186C9C3AB864E "点击放大")

4. 左侧导航栏新增"新版本-准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/uua8lP6fTZyeXQkDfCLvUA/zh-cn_image_0000002764954621.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFD240F2C406756B9F545361B036257EF9AD35C9B6B70653F0554681FDEC43CA "点击放大")


5. 如需修改应用信息，点击左侧导航栏"应用信息"或者右侧"应用信息"进行编辑，完成后点击"下一步"，将再次跳转至"新版本-准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/y_Ryd0SMRqiQMOe33lW_-w/zh-cn_image_0000002735251908.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BC345CE048081BBBB6FD4B5065A8C1C585F0C9A8EA658D092A08F78BC7DB0AC "点击放大")


6. 在"软件版本"区域点击"去选择"，在弹出的窗口中上传或者选取软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/wuIXRsWYTpmNwMmUUDb2Eg/zh-cn_image_0000002764771999.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4B36DEE384515B02A4AC316FDC2F82176DD71A7C088BCA9E632634B0A7E3501 "点击放大")

   * 如需更新软件包，您可以点击"上传新版本"，上传本地软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/GJOZthxyQE6FXHrHodnz4Q/zh-cn_image_0000002764772049.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE5E33E07E425074CCFDCE23AB9AE4A4F542A7E213173DF60E46BAC042C2A89B "点击放大")

   * 若无需更新软件包，您可以直接在软件包列表中选择，点击"确认选取"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/deuALDWLQxiJWEeyc_D0Ng/zh-cn_image_0000002764932279.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D88C9A68DBD08D291E3A68321B64113AC336FBF5689699055EA8980357F12B3 "点击放大") 注意
     >
     > 请确保您上传的软件包versionCode不低于当前在架版本的versionCode，否则将无法选择使用，您可点击"上传"重新提交正确的软件包。


7. 在"发布类型"区域下设置相关参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/Lc7mY-B_RNKbHC2NgRkuJw/zh-cn_image_0000002718929182.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB9E67149ECE197AB7C180C48ADD9DAF78C1BEA142021CA400B2F8BF5E171DF2)

   |参数|说明|
   |:------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |发布类型|选择"分阶段发布"。|
   |生效时间|分阶段发布的生效周期。 分阶段发布开始时间不得早于当前时间，结束时间必须大于开始时间，生效周期最大365天。达到生效结束时间后，分阶段发布版本将自动转全网发布。暂停状态下，不会自动转全网发布。|
   |发布百分比|版本发布后可获取该版本的设备数占总数的比例。设置完成，在版本生效时间开始时立即按此比例进行随机分配。例如设置为50%，那么在版本生效时间段内，始终只能在50%的设备上获取该版本，该比例不会发生变化。 请输入整数或小数，数值必须大于0且小于100。如果输入小数，则最多保留小数点后两位。对于同一个分阶段发布版本，每修改一次发布范围的百分比，建议大于上一次的百分比数值。|
   |分阶段发布说明|填写您本次分阶段发布的备注信息，如发布特性等，要求1-500字符。 此说明不对用户或华为审核人员展示，仅展示在版本信息页面，供您自己参考。|


8. 完善其他相关信息后，点击"提交审核"，确认版本号无误后点击"确认"。提交成功后，应用版本状态更新为"正在审核"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/Bm9piccvQJmhg5VymibPvw/zh-cn_image_0000002735413026.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=5604A2E17DE574095A44A1954E620574CCAB9D1EBE9CBB2A38779F1F4C98375D "点击放大")

## 分阶段发布申请审核通过

分阶段发布审核通过但尚未达到生效时间：

* 左侧导航栏的"版本信息"变更为"待上架"状态。
* "版本信息"页面右上角显示"[更新分阶段发布](#section14611832111112)"和"[取消分阶段发布](#section1798894281212)"按钮。
* "版本信息"页面的"发布类型"区域显示"分阶段发布中"状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/YhchVfMdRS2lBMxHEv4kTQ/zh-cn_image_0000002735253498.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=963B84AF1CEEFF984C86A3D2E21AC548F0C23FC76490FAF42F5603D2FAA19A99)

在分阶段发布生效期间：

* 左侧导航栏的"版本信息"变更为"已上架"状态。
* "版本信息"页面右上角显示"[更新分阶段发布](#section14611832111112)"、"[暂停分阶段发布](#section891645219919)"、"[取消分阶段发布](#section1798894281212)"和"升级"按钮。
* "版本信息"页面的"发布类型"区域显示"分阶段发布中"状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/i9_prgPTQU61mmY_nM9xtg/zh-cn_image_0000002748529013.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E0F900C46F9389EBC8C140907494550BE6F98BF625F9B51E60F650F5C0B92CB)

## 暂停分阶段发布

在分阶段发布生效期间，您可以执行如下操作暂停分阶段发布：

1. 在"版本信息"页面右上角，点击"暂停分阶段发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/B_0iqdIuRIaw5JBVtf4H3g/zh-cn_image_0000002764773303.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFBAE75519B70362F4531FF82035E0343B428813B69BB2713A3CEADFE97BA16B "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/lvgmOOOuSum1x2k5mmjsng/zh-cn_image_0000002764934129.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BE5C0BEB8281AA84A45D7AEC1AAE74A58E5A55152EEE0FE29F2350DBA07B7B5 "点击放大")
   > 说明
   > * 暂停分阶段发布的申请无需人工审核。
   > * 暂停分阶段发布后，发布范围内的所有用户均无法在华为应用市场搜索到该版本的应用。

## 恢复分阶段发布

暂停分阶段发布后，您可以执行如下操作恢复分阶段发布：

1. 在"版本信息"页面右上角，点击"恢复分阶段发布"。
2. 在弹出的对话框中修改参数后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/UKjpbX-UQ_GomihJSzQM6A/zh-cn_image_0000002765094077.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B36B514A9F84214ED54FD91AFAD8B72B9EE1C3980338C739CD423B33E49ABE01 "点击放大")

   |恢复分阶段发布参数|说明|
   |:--------|:--------------------------------------------------------------------------------|
   |发布类型|您可以选择如下任一类型： * "全网发布"：根据发布国家或地区全网发布应用。完成选择后，后面三个参数不显示。 * "分阶段发布"：继续以分阶段发布的方式上架应用。|
   |生效时间|* 起始时间：不支持修改。 * 结束时间：支持修改。您需要保证整个分阶段发布的生效周期不超过365天。|
   |发布百分比|支持修改。对于同一个分阶段发布版本，每修改一次发布范围的百分比，建议大于上一次的百分比数值。|
   |分阶段发布说明|支持修改。要求1-500个字符。|

   > 说明
   > * 恢复分阶段发布的申请无需人工审核。
   > * 恢复分阶段发布后，发布范围内的用户可以在华为应用市场搜索到该版本的应用。

## 更新分阶段发布

### 适用场景

您可以在如下场景中更新分阶段发布：

* 分阶段发布的申请审核通过但尚未达到生效时间。
* 在分阶段发布生效期间。

### 操作步骤

您可以执行如下操作更新分阶段发布：

1. 在"版本信息"页面右上角，点击"更新分阶段发布"。
2. 在弹出的对话框中修改参数后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/PVmy818oRo2gPq-h2NB8_g/zh-cn_image_0000002735415668.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DEE7C703F853C2D24F043659F67BD24E779F2E4FA71185B30501F5D508E7D51 "点击放大")

   |更新分阶段发布参数|说明|
   |:--------|:---------------------------------------------------------------------------------------------------------------|
   |发布类型|您可以选择如下任一类型： * "全网发布"：根据发布国家或地区全网发布应用。完成选择后，后面三个参数不显示。 * "分阶段发布"：继续以分阶段发布的方式上架应用。|
   |生效时间|* 起始时间： * 若起始时间已生效，则不支持修改，置灰显示。 * 若起始时间未生效，则支持修改。您需要保证整个分阶段发布的生效周期不超过365天。 * 结束时间：支持修改。您需要保证整个分阶段发布的生效周期不超过365天。|
   |发布百分比|支持修改。对于同一个分阶段发布版本，要求发布百分比数值逐渐变大。|
   |分阶段发布说明|支持修改。要求1-500个字符。|

   > 说明
   > * 更新分阶段发布的申请无需人工审核。
   > * 更新分阶段发布后，在发布范围内新增的用户也可以在华为应用市场搜索到该版本的应用。

## 取消分阶段发布

分阶段发布审核通过后，您可以执行如下操作取消分阶段发布：

1. 在"版本信息"页面右上角点击"取消分阶段发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/rJP-HNkkQBisDuU-nAAaPw/zh-cn_image_0000002765095255.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=A351B6774D093F2F85CF0FE1E67CDE61C40CAF8364F860C0F14400FD729896F5 "点击放大")

   > 说明
   > * 取消分阶段发布的申请无需人工审核。
   > * 取消分阶段发布后，发布范围内的所有用户均无法在华为应用市场搜索到该版本的应用。

## 查看分阶段发布历史操作记录

您可以在"发布类型"区域下查看"分阶段发布历史记录"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/EehS5Y2DS5KjR7WC4g7a3A/zh-cn_image_0000002719089112.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF2796521060BC2CE5E7C11119E056B4238EA0AE3C0AB7FA9BC8B1D078E2632C)

## 分阶段发布版本转全网版本

### 自动转全网版本

分阶段发布的生效周期结束后，将自动转全网发布版本。

### 手动转全网版本

点击"恢复分阶段发布"或"更新分阶段发布"，"发布类型"选择"全网发布"，即可将分阶段发布版本转为全网版本。
> 说明
>
> 分阶段发布版本转为全网版本后，账号持有者、管理员和应用管理员会收到邮件和短信通知，海外开发者仅收到邮件通知。

## 升级分阶段发布版本

在分阶段发布版本页面中，您可以点击右上角的"升级"，进行分阶段版本的升级，请勿点击全网版本进行升级。"发布类型"区域下的信息填写与[提交分阶段发布申请](#section1252218167912)时一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/SUuY3nXWSgGTK4ZcQa4qLA/zh-cn_image_0000002735256138.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D15C4EE30FCB6CA967E24DAD5073D6C217325599F41AA1DF88769D11ECA93098 "点击放大")
> 注意
>
> * 一个应用只能有一个在架的分阶段发布版本。
> * "分阶段发布"版本只能升级为更高的"分阶段发布"版本。"全网发布"版本可以升级为更高的"分阶段发布"版本或"全网发布"版本。
> * 如需升级全网版本，请先将当前在架的分阶段版本提前全网发布，或取消分阶段发布。

## 回退分阶段发布版本

分阶段发布版本不支持回退功能。

## 下架分阶段发布版本

* 取消分阶段发布后，分阶段发布版本会立即下架，无需人工审核。


* 全网版本下架审核通过后，分阶段发布版本也将随之下架。

