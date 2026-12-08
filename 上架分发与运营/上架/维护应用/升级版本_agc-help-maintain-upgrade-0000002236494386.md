# 升级版本

应用上架后，如果您需要修改应用的分发国家、修改软件包等，需在HarmonyOS 开发者中心中提交新版本给华为进行审核。审核通过后，用户将在华为应用市场搜索到最新的应用版本。

## 前提条件

您已准备好需要更新的材料或信息，例如新版本软件包、新应用素材等。

## 创建新版本

在HarmonyOS 开发者中心提交版本升级申请前，请先创建新版本。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航栏选择"分发 > 应用上架 > 版本信息"，点击已在架的版本信息。
4. 点击右上角"升级"，左侧导航栏新增"新版本 - 准备提交"页面。 说明
   >
   > 如果存在最后一个版本未完成上架，可能"升级"按钮不存在，同时左侧"版本/升级"菜单置灰，不可点击。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/OgAJSwYSQVuoikBArwgcKw/zh-cn_image_0000002765483845.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB195059FCD96EB2002E5B860689615C237EC261D86CA810253D727F522EDC50 "点击放大")

## 更新应用信息

如需修改应用信息，点击左侧导航栏"应用信息"进行编辑，完成后点击"下一步"，进入"新版本 - 准备提交"页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/S8rNAw3eQS26Tf3zK7FZjw/zh-cn_image_0000002765467065.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=130D537BE142D0BB84830703DFB3E198FCBCB0D0CC72BBCE98A1C7B26C01FCA1 "点击放大")

## 上传新版本软件包

在"新版本 - 准备提交"页面的"软件版本"栏点击"去选择"，在弹出的软件包选取窗口点击"上传"，上传本地APP软件包。
> 说明
>
> 请确保您上传的软件包versionCode不低于当前在架版本的versionCode。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/Ma0xBydESQSP_HEdZAcnbA/zh-cn_image_0000002765468191.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8888CC5A0A31BFED18FE760FC11FBACD1427EF67BCA804CDD2EF51E206BF96A0 "点击放大")

## 选择发布类型

如当前上架版本为全网发布，本次升级您可选择全网发布或分阶段发布。

* 如您选择全网发布，设置"发布类型"为"全网发布"。
* 如您选择分阶段发布，设置"发布类型"为"分阶段发布"，然后填写相关参数，具体参见[分阶段发布应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-phased-release-7day-0000002279615726)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/oQ-B2QQyScyaCJjIpQOxGA/zh-cn_image_0000002719089418.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5549F19CF077F5F640064FB2E34FE3261BE4C0944CBC4D6662AC64C190039510)

## 更新其他版本信息

如需更新其他版本信息，请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-0000002271695230)下对应应用类型的发布指导。

> 注意
>
> 在架应用不支持更改付费情况。如您想更改应用的付费情况，需下架并删除已上架应用，在重新发布应用时设置付费情况。

## 提交审核

所有信息确认无误后，点击右上角"提交审核"。

* 如系统弹出如下提示，确认软件包版本号无误后，点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/nLrQWbyNSeKMgLOO2N_9wA/zh-cn_image_0000002719089408.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=22D944FC7DC99D2B6AFCFEDA3D2E34DEE6CD264A305E89C58BEF9C7007FCE293)

* 如系统弹出如下提示，表示您上传的软件包versionCode与当前在架版本的versionCode相同。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/7x_Sr_-WS8-liZIrrMMXOw/zh-cn_image_0000002748529297.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6C0BAFC71CFE84276F8C04BB7425553C1BDB1F640A17C8B147E47C5AD5E6C45)
  * 如您确认不更改versionCode，点击"确认"即可。但需注意，如果新版本软件包的versionCode和当前在架版本的versionCode相同，已安装相同版本号的用户将无法升级到此版本，华为应用市场客户端显示的版本更新日期保持不变，依旧为在架版本的发布日期。
  * 如果发现versionCode错误，点击"取消"，重新上传正确的软件包。
* 若弹出其他错误码，可参考[版本升级错误码说明](https://developer.huawei.com/consumer/cn/doc/app/agc-help-update-errorcode-0000002322270833)了解问题原因与解决方案。

提交成功后，应用状态更新为"正在审核"。审核通过后，应用升级成功。

## FAQ

### 软件包签名不一致如何处理？

当您在"版本选取"窗口选择上传的软件包并点击"提交审核"后，系统将立即校验开发者签名的一致性。如果当前提交审核的软件包的开发者签名与在架版本的开发者签名不一致，系统会弹出提示框，您可根据实际情况做出选择。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/amwFolaZSQaV7s57eyosTw/zh-cn_image_0000002748609397.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDD963F45729F8DA3C88C224B66DA2D0C81A3C06DCBA35D423EDDB6D2DAE2F73)

**软件包签名校验规则：**

* 通过分阶段发布的应用在转为全网发布前，系统校验应用签名时以全网在架应用版本签名为准。
* 若提交审核的版本基于全网在架版本升级，则和全网在架版本的签名进行比较。

**签名不一致处理方式：**

* 若您因密钥丢失等情况需更换应用签名，请点击"确认"继续提交版本审核。
* 若您因使用了错误的签名或上传了错误的软件包而导致签名不一致，可点击"取消"或关闭提示框，返回"版本选取"窗口，点击"上传"重新上传与当前在架版本签名一致的软件包。

