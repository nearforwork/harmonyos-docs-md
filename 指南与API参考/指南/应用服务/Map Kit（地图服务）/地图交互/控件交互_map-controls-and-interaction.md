# 控件交互

## 场景介绍

从6.1.0(23)开始，支持在地图左下角设置审图号。

本章节将向您介绍如何使用地图的控件。

控件是指浮在地图组件上的一系列用于操作地图的组件，例如缩放按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/8NzYDQp8T-uisTcJGdr_Sw/zh-cn_image_0000002840626003.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7BF01E041558D479DA955962203A0690D54AEA936F5B6F4FBED34D322130947)、定位按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/RT0d9y2QQB2gSni9peM3Dw/zh-cn_image_0000002812586148.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A2A0A564A2B877F5ABAE04EF481EF8FE2AEDBF8A2CE343FDCF34167860CFB7E)、比例尺![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/5W1FWLIXTHOGVpxHb98lsw/zh-cn_image_0000002812746152.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=8285185E9CF306C2485A3ED9F215C0750F2A80CEEFEED628990F2E57C69FB6E4)等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/SiqcfpIoTDSgC5nhMSYr9w/zh-cn_image_0000002840745995.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A3C9B3E9C63AFC00412B432883D1B71BA787CE25075F3EE814724338A983E9C "单击放大")

## 接口说明

以下是地图的控件相关接口，该功能有2种实现方式：

* 地图初始化时，可在初始化参数[MapOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mapoptions)中设置是否启用控件功能，详细讲解见[显示地图](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-presenting)章节。

* 通过调用[MapComponentController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller)提供的set方法实现相关控件的开启或关闭。

|接口名|描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------|
|[setZoomControlsEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setzoomcontrolsenabled)(enabled: boolean): void|设置是否启用缩放控制器。|
|[setMyLocationEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setmylocationenabled)(myLocationEnabled: boolean): void|设置是否启用我的位置图层。|
|[setMyLocationControlsEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setmylocationcontrolsenabled)(enabled: boolean): void|设置是否启用我的位置按钮。|
|[setScaleControlsEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setscalecontrolsenabled)(enabled: boolean): void|设置是否启用比例尺。|
|[setScalePosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setscaleposition)(point: [mapCommon.MapPoint](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappoint)): void|设置比例尺控件的位置。|
|[setAlwaysShowScaleEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setalwaysshowscaleenabled)(enabled: boolean): void|设置是否始终显示比例尺。|
|[setCompassControlsEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setcompasscontrolsenabled)(enabled: boolean): void|设置是否启用指南针。|
|[setLogoAlignment](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setlogoalignment)(alignment: [mapCommon.LogoAlignment](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#logoalignment)): void|设置地图Logo的对齐方式。|
|[setApproveNumberEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setapprovenumberenabled)(enabled: boolean): void|设置是否显示审图号，只有路由地在中国才会显示。|

## 开发步骤

mapController对象在初始化地图时获取，初始化地图功能在[显示地图](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-presenting)章节中有详细讲解。

### 缩放控件

Map Kit提供了内置的缩放控件，默认情况下是开启的。

```typescript
// 开启缩放控件
this.mapController.setZoomControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/WSJNpCbmRgiznNEbrNl0Fg/zh-cn_image_0000002840626005.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=366F2085D1BE5524BF7B4C40EE6762A5E3D1B0910082B290CA3B90FB814CC1A3 "单击放大")

### 比例尺

Map Kit提供了内置的比例尺控件，默认情况下是关闭的。

```typescript
// 开启比例尺控件
this.mapController.setScaleControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Lkosd8s8QtK5xnTz8XSmEg/zh-cn_image_0000002812586150.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA5C1176FFC3C375F5D5ACE9E7130563DBEB10A794FB055943B318DE56AA540C "单击放大")

**调整比例尺位置：**

可通过[setScalePosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setscaleposition)方法设置比例尺控件的位置。

```typescript
let point: mapCommon.MapPoint = {
  // 以当前地图组件左上角为原点，向右移动1000px
  positionX: 1000,
  // 以当前地图组件左上角为原点，向下移动1000px
  positionY: 1000
};
this.mapController.setScalePosition(point);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/rooFAzdoSl2rIQmBJmz2WQ/zh-cn_image_0000002812746154.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=B53B9DFCC7ED9F87487F24D05579D3AA0B43996E86F30727982F53C9F819C78E "单击放大")

**获取当前层级的比例尺大小：**

可通过[getScaleLevel](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#getscalelevel)方法获取当前层级比例尺大小。

```typescript
let level = this.mapController.getScaleLevel();
```

**获取比例尺控件宽高：**

可通过[getScaleControlsHeight](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#getscalecontrolsheight)和[getScaleControlsWidth](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#getscalecontrolswidth)方法获取当前比例尺控件宽高。

```typescript
// 获取比例尺控件的高度
let height = this.mapController.getScaleControlsHeight();
// 获取比例尺控件的宽度
let width = this.mapController.getScaleControlsWidth();
```

**设置比例尺控件常显：**

可通过[setAlwaysShowScaleEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setalwaysshowscaleenabled)方法设置比例尺控件常显，通过[isAlwaysShowScaleEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#isalwaysshowscaleenabled)方法查询比例尺控件是否常显。

```typescript
// 设置比例尺控件常显
this.mapController.setAlwaysShowScaleEnabled(true);
// 查询比例尺控件是否常显
let scaleEnabled: boolean = this.mapController.isAlwaysShowScaleEnabled();
```

### 指南针

Map Kit提供了内置的指南针控件，默认情况下是开启的，控件位置默认显示在地图的右上角。如果是启用状态，当地图不是指向正北方向或者发生倾斜时，地图右上角会显示一个指南针图标，点击指南针可使地图旋转为正北方向并且取消倾斜；当地图为正北方向且未发生倾斜时，指南针图标隐藏。如果是禁用状态，将不会显示指南针图标。

```typescript
// 开启指南针控件
this.mapController.setCompassControlsEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/pfaHJyDySeirTGd46wMRZQ/zh-cn_image_0000002840745997.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC387B0F465B1A5C23354E6174031100DF16882551F6011A17E00EDE7130A656 "单击放大")

**调整指南针位置：**

可通过[setCompassPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setcompassposition)方法设置指南针控件的位置。

```typescript
let point: mapCommon.MapPoint = {
  // 以当前地图组件左上角为原点，向右移动1000px
  positionX: 1000,
  // 以当前地图组件左上角为原点，向下移动1000px
  positionY: 1000
};
this.mapController.setCompassPosition(point);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/pIJ3zRbgQFiwOf2HTCHLUA/zh-cn_image_0000002840626007.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=05507AC45BC025D2EF9F0C3F657CB0A69248BCD09D63FCF0543B62F8724A9645 "单击放大")

### 地图Logo

Map Kit提供了调整地图Logo对齐方式的方法[setLogoAlignment](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setlogoalignment)和调整地图边界与Logo之间的间距的方法[setLogoPadding](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setlogopadding)。需注意，地图Logo不允许被遮挡，可通过[setLogoPadding](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setlogopadding)方法设置地图边界区域，来避免logo被遮挡。

```typescript
// 将Logo放置在右下角位置
this.mapController.setLogoAlignment(mapCommon.LogoAlignment.BOTTOM_END);
// 设置地图边界与Logo之间的间距，单位：px
let padding: mapCommon.Padding = {
  right: 50,
  bottom: 50
};
this.mapController.setLogoPadding(padding);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/bRFLY3WWQLaFQXB8RRIILA/zh-cn_image_0000002812586152.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BE386FCB23B1F454DB89A8ED6D484DC38ED3E110D8D3BBBE96D769A054BF069 "单击放大")

### 审图号

审图号是指国家对地图产品进行审核并颁发的编号，用于标识地图已通过国家测绘地理信息局的审查。

Map Kit通过方法[setApproveNumberEnabled](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#setapprovenumberenabled)展示审图号。如图左下角：

```typescript
// 显示审图号
this.mapController.setApproveNumberEnabled(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/wYGj9rCjSlihFIGWcysGUw/zh-cn_image_0000002812746156.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEC6C8F838A451E8830D04ABF9C54945D40AF8B0D6BF335C28B810B4016EBE74 "单击放大")

