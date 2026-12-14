# PGD World组件

PGD World组件为World管理模块。

通过创建该组件可以新建IECSWorld，实时显示World中的实体数量，并提供给PGD Entity等组件使用。

## 界面布局

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/zguMj0mgSOyDRUVc2EkZlw/zh-cn_image_0000002494263456.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E90D138C6ED5DB24FFCC576C987BDE36B3758009A0A306CAE9FC2E6643A53D3)

|界面|说明|
|:-----------|:----------------------------------------------------------------|
|Entity Count|该World下存在的Entity数量。 新建PGD Entity组件或使用该World在运行时创建Entity时该数值会随之变化。|

## 创建PGD World组件

1. 在场景中新建GameObject，或选中已创建好的GameObject，进入Inspector，
2. 选择"Add Component > PGD > PGD World"，添加PGD World组件，可用于挂载至PGD Systems、PGD Spawner组件中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/XTwUa_q4SdikIlyny4Re4w/zh-cn_image_0000002526578959.gif?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0DAA321DE49FFB5B337ACB74381284763549967F7929D2B1B97FB5962DADC9B "点击放大")

