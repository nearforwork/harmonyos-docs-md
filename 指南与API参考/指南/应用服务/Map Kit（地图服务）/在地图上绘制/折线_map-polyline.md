# 折线

## 场景介绍

本章节将向您介绍如何在地图上绘制折线、设置折线分段颜色、设置折线可渐变、绘制纹理。

折线主要用于展示步行、驾车、骑行等各类导航路线，同时可记录并呈现用户的运动轨迹及历史行程信息。此外，在区域边界标注、距离测量、管网线路布局以及活动路径可视化等场景中也有广泛应用。

5.0.3(15)开始，支持折线绘制纹理功能；26.0.0开始，支持折线添加文字。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/gtqsnzZhSy2wiuPTOkvRpA/zh-cn_image_0000002829708131.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1183E2B287343769DD66C4EDE9CB847B0ADA408F73599CA3B87FA36A745BB26 "单击放大")

## 接口说明

添加折线功能主要由[MapPolylineOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappolylineoptions)、[addPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#addpolyline)和[MapPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)提供，更多接口及使用方法请参见[接口文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)。

|接口名|描述|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|
|[MapPolylineOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappolylineoptions)|折线参数。|
|[addPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mapcomponentcontroller#addpolyline)(options: [mapCommon.MapPolylineOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappolylineoptions)): Promise<[MapPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)>|在地图上添加一条折线。|
|[MapPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)|折线，支持更新和查询相关属性。|

## 开发步骤

### 添加折线

1. 导入相关模块。

   ```typescript
   import { MapComponent, mapCommon, map } from '@kit.MapKit';
   import { AsyncCallback } from '@kit.BasicServicesKit';
   ```

2. 添加折线，在callback方法中创建初始化参数并新建[MapPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)。

   ```TypeScript
   @Entry
   @Component
   struct MapPolylineDemo {
     // ...
     private mapOptions?: mapCommon.MapOptions;
     private mapController?: map.MapComponentController;
     private callback?: AsyncCallback<map.MapComponentController>;
     private mapPolyline?: map.MapPolyline;

     aboutToAppear(): void {
       // 地图初始化参数
       this.mapOptions = {
         position: {
           target: {
             latitude: 31.98,
             longitude: 118.78
           },
           zoom: 14
         }
       };
       this.callback = async (err, mapController) => {
         if (!err) {
           this.mapController = mapController;

           // polyline初始化参数
           let polylineOption: mapCommon.MapPolylineOptions = {
             points: [
               { longitude: 118.78, latitude: 31.975 },
               { longitude: 118.78, latitude: 31.982 },
               { longitude: 118.79, latitude: 31.985 }
             ],
             clickable: true,
             startCap: mapCommon.CapStyle.BUTT,
             endCap: mapCommon.CapStyle.BUTT,
             geodesic: false,
             jointType: mapCommon.JointType.BEVEL,
             visible: true,
             width: 10,
             zIndex: 10,
             gradient: false
           }
           // 创建polyline
           try {
             this.mapPolyline = await this.mapController.addPolyline(polylineOption);
           } catch (e) {
             console.error(`Failed to create the mapPolyline, code is：${e.code}, message is ${e.message}`);
           }
         } else {
           console.error(`Failed to initialize the map, code is：${err.code}, message is ${err.message}`);
         }
       };
     }

     build() {
       // ...
         Stack() {
           Column() {
             MapComponent({ mapOptions: this.mapOptions, mapCallback: this.callback });
           }.width('100%')
         }.height('100%')

         // ...
     }
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/X_Ivy5RfSgOqQxgVUK7nEA/zh-cn_image_0000002829748073.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6A15B2D945EB74FF84994DFB027E6E49C97DCD1A2AA8AB988E30BD4373FE131 "单击放大")

### 设置折线分段颜色

方法一：新建折线时在[MapPolylineOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappolylineoptions)的colors属性中设置折线分段颜色值。

```TypeScript
let polylineOption: mapCommon.MapPolylineOptions = {
  points: [
    { longitude: 118.78, latitude: 31.975 },
    { longitude: 118.78, latitude: 31.982 },
    { longitude: 118.79, latitude: 31.985 }
  ],
  clickable: true,
  startCap: mapCommon.CapStyle.BUTT,
  endCap: mapCommon.CapStyle.BUTT,
  geodesic: false,
  jointType: mapCommon.JointType.BEVEL,
  visible: true,
  width: 10,
  zIndex: 10,
  // 设置颜色
  colors: [0xffffff00, 0xff000000],
  gradient: false
};
```

方法二：调用[MapPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)的[setColors](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline#setcolors)()方法。

```typescript
let colors = [0xffffff00, 0xff000000];
this.mapPolyline.setColors(colors);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/_NvrvxIdSVO3EpKOaRKQdQ/zh-cn_image_0000002801308218.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8987CC230F90E161C9AF8EE8904182FC13976EDAD85115D78B389DFF02A2626 "单击放大")

### 设置折线可渐变

方法一：[MapPolylineOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappolylineoptions)的gradient属性设置为true。

```TypeScript
let polylineOption: mapCommon.MapPolylineOptions = {
  points: [
    { longitude: 118.78, latitude: 31.975 },
    { longitude: 118.78, latitude: 31.982 },
    { longitude: 118.79, latitude: 31.985 }
  ],
  clickable: true,
  startCap: mapCommon.CapStyle.BUTT,
  endCap: mapCommon.CapStyle.BUTT,
  geodesic: false,
  jointType: mapCommon.JointType.BEVEL,
  visible: true,
  width: 10,
  zIndex: 10,
  colors: [0xffffff00, 0xff000000],
  // 设置颜色折线可渐变
  gradient: true
};
```

方法二：调用[MapPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)的[setGradient](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline#setgradient)()方法。

```typescript
this.mapPolyline.setGradient(true);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/wq3yEmG3S7G0KzjtnAQyQg/zh-cn_image_0000002801148278.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA948F02454660F666FB679D930B0F41BF44FC4A60E0969D925DEAE424F57323 "单击放大")

### 绘制纹理

方法一：新建折线时在[MapPolylineOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappolylineoptions)的customTexture属性设置折线纹理。

```TypeScript
let polylineOption: mapCommon.MapPolylineOptions = {
  points: [
    { latitude: 32.220750, longitude: 118.788765 },
    { latitude: 32.120750, longitude: 118.788765 },
    { latitude: 32.020750, longitude: 118.788765 },
    { latitude: 31.920750, longitude: 118.788765 },
    { latitude: 31.820750, longitude: 118.788765 }
  ],
  clickable: true,
  jointType: mapCommon.JointType.DEFAULT,
  width: 20,
  // 图标需存放在resources/rawfile目录下
  customTexture: 'icon/naviline_arrow.png'
}
```

方法二：调用[MapPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)的[setCustomTexture](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline#setcustomtexture)方法。

```TypeScript
await this.mapPolyline.setCustomTexture('icon/naviline_arrow.png');
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/dTbF5f6hRiyf3vH9OTYIYw/zh-cn_image_0000002829708133.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=7225B10E3A974FB6D15ED6A3BCB450839261C78254D999DFDE68159EC4ACA984 "单击放大")

### 折线设置分段纹理

新建折线时利用在[MapPolylineOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-common#mappolylineoptions)的customTextures和customTextureIndexes属性设置折线分段纹理。

```TypeScript
import { image } from '@kit.ImageKit';

// ...
// 数组存放图片内容
let customTextures: (ResourceStr | image.PixelMap)[] = [];
// 图标存放在resources/rawfile，'icon/img.png'参数值传入rawfile文件夹下的相对路径
customTextures.push('icon/img.png');
customTextures.push('icon/img_1.png');
let cusIndexNumber: number[] = [];
// customTextureIndexes数组长度必须与points数组长度相同，每个值对应customTextures中的索引，图片从数组第二个元素开始
cusIndexNumber.push(0, 0, 1);
// polyline初始化参数
let polylineOption: mapCommon.MapPolylineOptions = {
  points: [
    { longitude: 118.78, latitude: 31.975 },
    { longitude: 118.78, latitude: 31.982 },
    { longitude: 118.79, latitude: 31.985 }
  ],
  clickable: true,
  startCap: mapCommon.CapStyle.BUTT,
  endCap: mapCommon.CapStyle.BUTT,
  jointType: mapCommon.JointType.BEVEL,
  width: 30,
  // 图标需存放在resources/rawfile目录下
  customTextures: customTextures,
  customTextureIndexes: cusIndexNumber
};
let mapPolyline = await this.mapController.addPolyline(polylineOption);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/sWPKzYxEQjyxWd_2gvyNSQ/zh-cn_image_0000002829748075.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=826FB9231C833C1243DA92CC417450E002C97869738E41840FE1923FC72B5AE9 "单击放大")

### 折线添加文字

新建折线后可调用[MapPolyline](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline)的[addLineText](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline#addlinetext)方法给折线添加文字，通过[removeLineText](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-mappolyline#removelinetext)方法可删除折线文字。

```TypeScript
// 添加折线文字
let textLine: mapCommon.LineText = {
  lineNames: ['第一段文字', '第二段文字'],
  lineNameIndexes: [0, 1, 1, 2],
  nameOnRight: false,
  color: 0xFF000000,
  fontSize: 15,
  strokeColor: 0xFFFFFFFF,
  fontStyle: 0
};
this.mapPolyline.addLineText(textLine);
// ...

// 删除折线文字
this.mapPolyline.removeLineText();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/cLT7sGdCR4um2B6LsozJqA/zh-cn_image_0000002801308220.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DACA5A00BFC4BBC4FB0EDDCF8BF1F2FA45D325965EF7100BA204E5C6D0D9380 "单击放大")

