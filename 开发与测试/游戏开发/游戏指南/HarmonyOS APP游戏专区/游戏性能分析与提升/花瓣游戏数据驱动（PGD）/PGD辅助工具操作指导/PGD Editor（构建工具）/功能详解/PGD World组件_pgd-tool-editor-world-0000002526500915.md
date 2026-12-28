# PGD World组件

PGD World组件为World管理模块。

通过创建该组件可以新建IECSWorld，实时显示World中的实体数量，并提供给PGD Entity等组件使用。

## 界面布局

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/zguMj0mgSOyDRUVc2EkZlw/zh-cn_image_0000002494263456.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=36A6DD89C7D57C42968EEE6EBE427D37D3E3D32BB670D1060AA0ED6A9305DC14)

|界面|说明|
|:-----------|:----------------------------------------------------------------|
|Entity Count|该World下存在的Entity数量。 新建PGD Entity组件或使用该World在运行时创建Entity时该数值会随之变化。|

## 创建PGD World组件

1. 在场景中新建GameObject，或选中已创建好的GameObject，进入Inspector，
2. 选择"Add Component > PGD > PGD World"，添加PGD World组件，可用于挂载至PGD Systems、PGD Spawner组件中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/XTwUa_q4SdikIlyny4Re4w/zh-cn_image_0000002526578959.gif?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=141EC0AF72F0A6AB358C4D14FE90CB3F5A6D26F432B618A5EBCA4333286B7DF0 "点击放大")

