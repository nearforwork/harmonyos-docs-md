# 分阶段发布（仅支持应用市场）

在当前上架版本为全网发布时，您可以采用分阶段发布的方式进行应用升级。采用分阶段发布，您可以先向一定比例的用户发布更新的版本，然后再逐步提升用户比例，最终实现全网发布。通过小范围的版本更新，您可以快速获取用户对新版本的反馈意见，降低全网发布后版本出现问题的风险。

## 前提条件

* 分阶段发布的应用/元服务必须存在全网在架的版本。
* 元服务仅支持在中国大陆地区进行分阶段发布。
* 分阶段发布支持的设备类型为：手机、平板、PC/2in1、智慧屏、运动手表、智能手表。

## 提交分阶段发布申请

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"。
2. 在应用列表选择待升级应用或者元服务，进入应用详情页面。


3. 选择"应用上架 > 版本信息"，在页面右上角点击"升级"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/LE_IwIRMRLGllMLIjLVZvA/zh-cn_image_0000002764174682.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F883AF653122A56E687E0543DE423B22C5F84BF2C90C6E3AF897315681AC6D "点击放大")

4. 左侧导航栏新增"新版本-准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/S0kuSlA2QWCpHf5yMS9DhA/zh-cn_image_0000002764014760.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F406C08124E01E63A0327BBF373021ED0D7E0764B5F6F1FFA257123D22876E "点击放大")


5. 如需修改应用信息，点击左侧导航栏"应用信息"或者右侧"应用信息"进行编辑，完成后点击"下一步"，将再次跳转至"新版本-准备提交"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/tw6jqPrqTW-jm_pqr-ECRQ/zh-cn_image_0000002764174690.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=709C502C70E8ED3C80C7C65AF0EB679D7402D47626DA104C68BB671F330EDB7F "点击放大")


6. 在"软件版本"区域点击"去选择"，在弹出的窗口中上传或者选取软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/pUODoFJQTLCjAMSsWo955g/zh-cn_image_0000002764014764.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACB77BE56C2F1009A2256FA8CDBEB439E3451075CA2F4FB8E16A978A8452387B "点击放大")

   * 如需更新软件包，您可以点击"上传新版本"，上传本地软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/n2M7WsXqTCm74whRk6GuWQ/zh-cn_image_0000002764174692.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBEA1EF68A9CAB00D60B96A1C8F8A0345283ED4169432A56A288EBCC5F4E5972 "点击放大")

   * 若无需更新软件包，您可以直接在软件包列表中选择，点击"确认选取"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/Kru1Qv9XTCWX5kWf1Xrtaw/zh-cn_image_0000002764014766.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F16C185D9E6054EE23C0061A82A2255885B28AD520F0A4802FD4C1951FA516F "点击放大") 注意
     >
     > 请确保您上传的软件包versionCode不低于当前在架版本的versionCode，否则将无法选择使用，您可点击"上传"重新提交正确的软件包。


7. 在"发布类型"区域下设置相关参数。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/vvLL20sJQfS5NtDLvCDl5A/zh-cn_image_0000002764174696.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=680B1B85BAF9D46C36B7CE3A65D7EBE0BF772AC0990A78BDC8C54C5912C370C0)

   |参数|说明|
   |:------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |发布类型|选择"分阶段发布"。|
   |生效时间|分阶段发布的生效周期。 分阶段发布开始时间不得早于当前时间，结束时间必须大于开始时间，生效周期最大365天。达到生效结束时间后，分阶段发布版本将自动转全网发布。暂停状态下，不会自动转全网发布。|
   |发布百分比|版本发布后可获取该版本的设备数占总数的比例。设置完成，在版本生效时间开始时立即按此比例进行随机分配。例如设置为50%，那么在版本生效时间段内，始终只能在50%的设备上获取该版本，该比例不会发生变化。 请输入整数或小数，数值必须大于0且小于100。如果输入小数，则最多保留小数点后两位。对于同一个分阶段发布版本，每修改一次发布范围的百分比，建议大于上一次的百分比数值。|
   |分阶段发布说明|填写您本次分阶段发布的备注信息，如发布特性等，要求1-500字符。 此说明不对用户或华为审核人员展示，仅展示在版本信息页面，供您自己参考。|


8. 完善其他相关信息后，点击"提交审核"，确认版本号无误后点击"确认"。提交成功后，应用版本状态更新为"正在审核"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/zaSQhQOEQfmsSxYb0pmeAQ/zh-cn_image_0000002764014768.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=213CE5DBF719EBABE68BC8D648C95B63B07CB9F76D6C818F59ED1E47AC37817B "点击放大")

## 分阶段发布申请审核通过

分阶段发布审核通过但尚未达到生效时间：

* 左侧导航栏的"版本信息"变更为"待上架"状态。
* "版本信息"页面右上角显示"[更新分阶段发布](#section14611832111112)"和"[取消分阶段发布](#section1798894281212)"按钮。
* "版本信息"页面的"发布类型"区域显示"分阶段发布中"状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/5RZc3twOSe6VpKIK06OCnw/zh-cn_image_0000002764174698.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4ED42CDCCB1BA1ED758C0E8734EE17DE2F8F2893F15ACC4A710D23CC851B370)

在分阶段发布生效期间：

* 左侧导航栏的"版本信息"变更为"已上架"状态。
* "版本信息"页面右上角显示"[更新分阶段发布](#section14611832111112)"、"[暂停分阶段发布](#section891645219919)"、"[取消分阶段发布](#section1798894281212)"和"升级"按钮。
* "版本信息"页面的"发布类型"区域显示"分阶段发布中"状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/xHySGR1YRtmLkL_yP7Y8qA/zh-cn_image_0000002764014772.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9527F81C98B0768291207C1371AD43CCC0772E21878870324902868944F4834E)

## 暂停分阶段发布

在分阶段发布生效期间，您可以执行如下操作暂停分阶段发布：

1. 在"版本信息"页面右上角，点击"暂停分阶段发布"。
2. 认真阅读弹出的提示框内容后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/L3CwVl_kQ3Gw5_Sio_ePkQ/zh-cn_image_0000002764174700.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C79CDA22FF12CCE7B1CBFEF4376E047F6B92F06A811A3FA2551BB6866B191F7 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/t2yySZuISVGefOuoULmZ0Q/zh-cn_image_0000002793413313.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3403ACE2011493FDC6557A73CE77D5B4864BD915471104D22B449056121A391 "点击放大")
   > 说明
   > * 暂停分阶段发布的申请无需人工审核。
   > * 暂停分阶段发布后，发布范围内的所有用户均无法在华为应用市场搜索到该版本的应用。

## 恢复分阶段发布

暂停分阶段发布后，您可以执行如下操作恢复分阶段发布：

1. 在"版本信息"页面右上角，点击"恢复分阶段发布"。
2. 在弹出的对话框中修改参数后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/wRosCCJ4SkWEdm3pVpL5Iw/zh-cn_image_0000002793493531.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4F1098AA22A37161AAF83E44F76BBE7FA9D8BFC1ABFD7A4A9B3A32C2C8C1C65 "点击放大")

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
2. 在弹出的对话框中修改参数后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/fVA90DZ8Tqefg1HlWZP2-Q/zh-cn_image_0000002793413315.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA196D0B6A2E4D75A56402DF6E8AF3E9AAAF9DAC47D298E81D1A462E314E95A4 "点击放大")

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
2. 认真阅读弹出的提示框内容后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/qrz-tXJ_SrGtLWTdBxgO_w/zh-cn_image_0000002793493533.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3C1F35742A1F70F20E72607FFF965D7766E5DCE87CC9A4B136F00927515E5A7 "点击放大")

   > 说明
   > * 取消分阶段发布的申请无需人工审核。
   > * 取消分阶段发布后，发布范围内的所有用户均无法在华为应用市场搜索到该版本的应用。

## 查看分阶段发布历史操作记录

您可以在"发布类型"区域下查看"分阶段发布历史记录"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/x_rB8x3iQfOnu4a0BUazbQ/zh-cn_image_0000002793413319.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B526B187A4F82AC6B7A64CCC4FC5CD8B9A7D799EF3B953DE7B8A90FD9906A23)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/UNnzjqCUSz-uMu0Zh5gNhQ/zh-cn_image_0000002793493537.png?HW-CC-KV=V1&HW-CC-Date=20261110T023230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CE8E1242AB1BBFDAE4D1C99538975E530A487B37E543DB93496C38526421510 "点击放大")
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

