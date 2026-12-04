# 分阶段发布（7天内自动更新）

**相对旧版分阶段发布，分阶段发布（7天内自动更新）具备以下全新能力：**

* 具备7天内按固定百分比覆盖用户的自动更新能力，百分比覆盖进程支持提速直至全网发布。
* 发布过程中所有用户主动下载均为新版本，旧版本用户也可以通过应用市场搜索下载新版本。
* 可实现指定用户的版本更新：先暂停分阶段发布，然后把AppGallery详情页链接通过应用内弹窗发给指定用户，引导用户更新到最新版本。
* 支持通过Publishing API进行分阶段发布的设置，详见[更新分阶段发布](https://developer.huawei.com/consumer/cn/doc/app/agc-help-publish-api-phased-release-0000002271000625)。
* 您可以选择让应用审核通过后立即上架，也可以指定一个特定时间上架（和全网发布指定时间上架一致）。

**注意**：在新分阶段发布版本上架成功后，即覆盖了全网在架包，应用内检查更新的接口需要做适配调整。

* 被百分比覆盖的用户，仍然可以使用[AppGallery Kit的检查更新接口](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-update)在应用内弹框引导更新，不受影响。


* 未被百分比覆盖的低版本用户，无法通过AppGallery Kit检查全网在架包的更新，但您可以在应用内弹框，引导这些用户升级到新的分阶段版本，具体操作请参见[应用市场详情页展示](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appgallery-productview-loadproduct)。

在当前上架版本为全网发布时，您可以采用分阶段发布（7天内自动更新）的方式进行应用升级。采用此方式发布，您可以按照1%、2%、5%、10%、20%、50%、100%的比例向已在应用市场开启自动更新应用的用户发布更新的版本。通过阶段性的版本更新，您可以快速获取用户对新版本的反馈意见，降低该版本出现问题的风险。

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
* 所有用户都可以在应用市场主动搜索并下载分阶段发布版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/x8Xd0gJvSSCsXL_U9LnJzg/zh-cn_image_0000002718929680.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=7579C6079B2D7699C5E321035CB6A1E19A2276F4A6DC012BCEFD8BEBB802414A)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/r9gs9yXTQ8evASUDQhJBKA/zh-cn_image_0000002748609587.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3C8F2B145385840469C9F50C80FE3FCA3CAC30585B258D052E2EC36D5135FB6 "点击放大")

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

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"。
2. 在应用列表选择待升级应用或者元服务，进入应用详情页面。
3. 选择应用上架 > 版本信息"，在页面右上角点击"升级"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/f5vfV4NnTS2yPhAE2hrWQA/zh-cn_image_0000002735436040.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=15AB0357378CF6E23C74E1743408554F399A7CA5060EF68375EA6839ED1D8653 "点击放大")
4. 左侧导航栏新增"新版本-准备提交"页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/cGWxyxcAQDWHkaxss6yFDw/zh-cn_image_0000002764955707.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=136BEDCA3F131D0BD01452F3365F93DB5F5FA7A99D0233D02791BBB689AB9EE4 "点击放大")
5. 如需修改应用信息，点击左侧导航栏"应用信息"或者右侧"应用信息"进行编辑，完成后点击"下一步"，将再次跳转至"新版本-准备提交"页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/dLXeUSrsRc-iLQCKMkG1_g/zh-cn_image_0000002765126107.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=195BEBAEC92B48B93F163E3A2898CB611E80D0D07997CE273A080DA1413A7BFC "点击放大")
6. 在"软件版本"区域点击"去选择"，在弹出的窗口中上传或者选取软件包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/phWBI2jESDabylWrx2Osug/zh-cn_image_0000002765118677.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B5CD07C44693EDFDF5A6905CFF689951051A019E955FA837BBB46FDE2644CD3 "点击放大")
   * 如需更新软件包，您可以点击"上传新版本"，上传本地软件包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/pmDklTMhROWhhRzkXrdiNw/zh-cn_image_0000002768020189.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C106E9C38603015ED078129BB15687D9C7EE63BB2B30E369929DBF4DB28010FD)
   * 若无需更新软件包，您可以直接在软件包列表中选择，点击"选取"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/Mf3YJlauR6mGECZ7Bg_jcg/zh-cn_image_0000002738541098.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD40C4CB4A1DF177F605DE7F0059F6A05E544858FBD7D4AD84CCF0B003172B86)
7. 在"发布类型"区域下设置相关参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/iKU0LndET_K-i7-jA7D7QQ/zh-cn_image_0000002765119769.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=15B7FB0DC5763C6180DF1D0759052E5F4D464FB797390DCD0D93E91BAFF2358E)

   |参数|说明|
   |:------|:--------------------------------------------------------------------|
   |发布类型|选择"分阶段发布（7天内自动更新）"。|
   |分阶段发布说明|填写您本次分阶段发布的备注信息，如发布特性等，要求1-500字符。 此说明不对用户或华为审核人员展示，仅展示在版本信息页面，供您自己参考。|

8. 完善其他相关信息后，点击"提交审核"，确认版本号无误后点击"确认"。提交成功后，应用版本状态更新为"正在审核"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/hVve8DOGRrOWejEtIkHiTQ/zh-cn_image_0000002764959955.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D820CD35A08C61342B4896F93FC145987F2F53C3FCCEE57EC792ED5953FDD275 "点击放大")

## 设置上架时间

您可以选择让应用审核通过后立即上架，也可以指定一个特定时间上架。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"。
2. 选择要发布的应用。
3. 左侧导航选择"应用上架 > 版本信息"下待发布的版本。
4. 进入"上架"区域，设置上架时间。 指定时间：选择时为您的本地时间，设置完成后，系统将自动转换成UTC标准时间，并显示在时间框后。

   > 说明
   >
   > 如果后续需要在指定时间前上架，可以[手动发布待上架应用](#section0726113812279)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/X9GpKGxsQ66OLkNZTqMPjA/zh-cn_image_0000002719089590.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D3593EF0C2DD6B00C65197D70401754EB4FFE0208FAF94F1AACC729DC4195A)

## 手动发布待上架应用

如果您之前设置指定时间上架，审核通过后，您又想在设定时间之前上架，则可以手动发布上架。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"。
2. 选择要发布的应用。
3. 左侧导航选择"应用上架 > 版本信息"下待发布的版本。
4. 点击右上角的"手动发布"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/vt1_6LD6TNKrkSrL3v9NQA/zh-cn_image_0000002764960247.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4075D187FA91B0B9949E677FECED3ABF27102A218005A068F99E0E7758B7B6EE "点击放大")

5. 点击"确认"。 手动发布一般在几分钟内生效。

## 分阶段发布（7天内自动更新）申请审核通过

分阶段发布（7天内自动更新）审核通过并上架生效后：

* 原有的在架版本会立即下架。
* 左侧导航栏的"版本信息"变更为"已上架"状态。
* "版本信息"页面右上角显示"[向所有用户发布](#section1599758104316)"、"[暂停分阶段发布](#section891645219919)"、"[下架分阶段发布版本](#section65201527144517)"和"[升级](#section29124512519)"按钮。
* "版本信息"页面的"发布类型"区域显示"分阶段发布中"状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/klwM_VbFSw-Ab25W4Jk_6Q/zh-cn_image_0000002735281688.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E85EA9BED05985D5DD4741BC043D1C598C9F4C2C00E22AA26C46569FCB705B95)

## 分阶段发布（7天内自动更新）自动更新

分阶段发布中，该应用会在7天的时间内每24小时按一定比例（1%、2%、5%、10%、20%、50%、100%）向已在应用市场开启自动更新应用的用户发布更新的版本。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/QmBGBtQgTlSOE2GuuDNYog/zh-cn_image_0000002748609581.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F52849D1D1FA698F2426F59C2FBEBDF8AF7C4A836BF992766E0408ACD56F1DB3)

## 分阶段发布（7天内自动更新）加速更新

当您觉得分阶段发布速度较慢，您可以使用加速更新的功能。若分阶段发布为暂停状态，则不支持加速更新。

1. 分阶段发布审核通过后，在版本信息页面发布类型处可以看到"加速更新"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/3pTBpT4PQoOqh38QSNBUnA/zh-cn_image_0000002735281710.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B3A5396F2162427296B8DBFDDBFF26D0774BB9B177674CE61F6A930823E7C1F)
2. 点击"加速更新"，弹出确认提示框。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/y8E_oax0QzqgZFE9Sg0BYQ/zh-cn_image_0000002719089580.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7B93BB4BA44C94C452C6F809E649BD3049F6A242D862C92A07BF80F089DB455)

3. 点击"确认"，分阶段发布进度由1%直接跳到2%。同时，分阶段发布历史记录增加一条记录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/l5EAx8mUQvCA8NyffyVOPA/zh-cn_image_0000002748609583.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=47D8B4ACD5A1DD16DF843780B16CE6F4BE0D26AA5C2D72164D217F4EE9D1F885)

4. 若加速更新到100%，"加速更新"按钮置灰。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Id8swi5yTl2iGouV9SIjkg/zh-cn_image_0000002748529503.jpg?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=649956B835F8E5E0F8DC33386EFE47264767DDBF425292018B7DB606E18232AA)

## 向所有用户发布

在分阶段发布生效期间，您可以执行如下操作向所有用户发布，即将分阶段版本转为全网版本：

1. 在"版本信息"页面右上角，点击"向所有用户发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/w_dQUFcqTD6Xxj6Ox_-nFg/zh-cn_image_0000002765121125.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6909C924B53B97C398747F6FD6676CBCB3772A1BCE5697CE75C09852C18172BF)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/wlySoa24Q76BOXevA-iabg/zh-cn_image_0000002764961261.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B93917C21A049E2C6A1D5FD4AD8F47AB1F315003D145508E85C6DAEF7D31D1F)

> 说明
>
> * 向所有用户发布的申请无需人工审核。
> * 向所有用户发布后，应用市场会立即向所有开启自动更新应用的用户自动更新新版本。

## 暂停分阶段发布

在分阶段发布生效期间，您可以执行如下操作暂停分阶段发布：

1. 在"版本信息"页面右上角，点击"暂停分阶段发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/rvrGXNC-Ql-Zrpc62woC4g/zh-cn_image_0000002765121523.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8FBC523C8A09BABCACD4CED06D4BDDE32228EF21DEB651E00D2FBF3D9AD4C1E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/EXDzkMxETmiMbuTxnAI6Bg/zh-cn_image_0000002735442114.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B5D8817EC75570B44A64B23210179E3694ADD57C94D67B191743C08A003D151)
> 说明
>
> * 暂停分阶段发布的申请无需人工审核。
> * 暂停分阶段发布后，系统不再扩大发布比例。已命中用户待更新列表中缓存的分阶段任务（因网络条件未达自动更新要求），仍将在闲时完成更新。
> * 最多累计暂停分阶段发布30天，第31天会自动恢复分阶段发布。

## 恢复分阶段发布

暂停分阶段发布后，您可以执行如下操作恢复分阶段发布：

1. 在"版本信息"页面右上角，点击"恢复分阶段发布"。
2. 在弹出的对话框中修改参数后，点击"确认"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/qnjJnEWXRduIjFsnhRpAZQ/zh-cn_image_0000002735282248.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6A4163AA2E89BF104DC3E21D3A2BD4EB5F61AC01F306076F03E8E686BA04B84)

|恢复分阶段发布参数|说明|
|:--------|:--------------------------------------------------------------------|
|分阶段发布说明|填写您本次分阶段发布的备注信息，如发布特性等，要求1-500字符。 此说明不对用户或华为审核人员展示，仅展示在版本信息页面，供您自己参考。|

> 说明
>
> * 恢复分阶段发布的申请无需人工审核。
> * 恢复分阶段发布后，应用市场会向百分比覆盖范围内开启自动更新应用的用户自动更新版本。

## 升级分阶段发布版本

分阶段发布中，您可以点击右上角的"升级"，发布一个新的分阶段版本或全网版本。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/zS61DOYiRUWEjuaq4bFeVg/zh-cn_image_0000002764961781.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=90DC447631EA233272265E70568FDC1A653B7F4F4D4F9EBE96B4A4798862B502 "点击放大")

## 下架分阶段发布版本

在分阶段发布生效期间，您可以执行如下操作申请版本下架：

1. 在"版本信息"页面右上角 点击"申请下架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/IGEJdgMXSDKfhsaPLX8YzA/zh-cn_image_0000002764961989.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=705CEDC88CA6AE95CDEAD7D6A9EA726DA4FD668087E0AEE18CDCA226D2F0A045)

2. 认真阅读弹出的提示框内容后，填写下架原因，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/_8ZlGxybTIegFaku-N_Pog/zh-cn_image_0000002718929666.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=78D2C68F37C0A7C096851452C2FD6F9CE9B2B28C7E488297308C027EB0F0FEC0)

> 说明
>
> * 申请下架的申请需人工审核。
> * 下架后，任何用户均无法在华为应用市场搜索到该应用。

## 查看分阶段发布历史操作记录

您可以在"发布类型"区域下查看"分阶段发布历史记录"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/6I7nlCvnQM6GD7PBO8Fbkg/zh-cn_image_0000002719089596.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EBB72E8E8093D81C15686DA0F477AB52B3307948CEB53674C78B263300A997B)

## 回退分阶段发布版本

分阶段发布过程中的版本暂不支持回退功能。

若您在发布过程中遇到版本问题，建议采取以下两种方式处理：

* 下架后重新上架：申请将当前问题版本下架，随后提交并上架一个新版本。
* 发布新分阶段版本：直接点击"升级"，发布一个新的分阶段版本。提交新版本后，您可以申请[审核加急](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-push-0000002312626049#section1043320011101)以加快发布流程。

从用户体验的角度出发，版本回退无法修复已受影响用户的实际问题，反而可能导致用户本地安装版本与线上版本不一致，引发舆情或误解。因此，我们建议您聚焦于发布新版本，确保所有用户能够升级至最新稳定版，从而从根本上解决问题。

