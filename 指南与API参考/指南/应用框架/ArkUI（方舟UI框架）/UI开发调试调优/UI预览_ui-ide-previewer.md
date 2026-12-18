# UI预览

DevEco Studio为开发者提供了UI预览功能，方便查看UI效果并随时调整页面布局。预览支持页面预览和组件预览。图1中左侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1BmYSAm8Qb2paX95nFpbXg/zh-cn_image_0000002838523827.png?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6E7D58F1B8DB87501AB3836B81804365E21D7F27F236237A303AE43DB996003)表示页面预览，右侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/-v2Dsk7lTjSG5-b39MDXOQ/zh-cn_image_0000002810523926.png?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DEF5FAD63C835AADBC2A223AF55FC97C79973C530BFD2CB18341F6C999F0665)表示组件预览。
> 说明
>
> 操作系统和真机设备的差异可能导致预览效果与真机效果不同。预览效果仅作参考，实际效果以真机为准。

**图1** 预览图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/Y0Rh-8tyTZOWYVpkE5WYDQ/zh-cn_image_0000002838483859.png?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E0E49F5FB7C80F324465204CCE5B06D36652D128F7B607841EE7F1A66572557)

## 页面预览

ArkTS应用/元服务均支持页面预览。页面预览通过在工程的ets文件中，给自定义组件添加[@Entry](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-create-custom-components#entry)装饰器，即可以查看当前UI页面效果。

* 启动方式：选中需要预览的ets页面，点击右侧侧边栏的Previewer按钮，启动页面预览。

* 热加载：在启动页面预览的前提下，添加、删除或修改UI组件后，通过Ctrl+S保存，预览器会同步刷新预览效果，无需重新启动预览。

* 路由能力：支持通过路由能力进行页面切换查看其他页面预览效果。

在页面预览的基础上，提供了极速预览和Inspector双向预览两种特性。下面将详细说明这两种特性。

### 极速预览

支持在修改组件的属性时，无需使用Ctrl+S进行保存，可以直接观察到修改后的预览效果。极速预览默认开启，若需关闭，点击预览器右上角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/2KgKHeLxSj6mHFzHcB5DWw/zh-cn_image_0000002810363932.png?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BFBC7A0F2E975E91DB3DF8859A3785BE9DB636B30082C9066E186A31C5E728B)即可。
> 注意
>
> 部分应用场景不支持极速预览：
>
> * 不显示的组件。
> * 新增或删除组件。
> * 包含private变量或无类型的controller的组件。
> * 使用了[@Builder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-builder)、[@Style](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-style)、[@Extend](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-extend)等装饰器的组件。
> * 修改使用import导入外部组件/模块的组件。
> * 修改状态变量。

效果如图2所示：

**图2** 极速预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/1eIFiU-8QlyKN-aw822PhQ/zh-cn_image_0000002838523829.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=4763274244A89883E8098D0FAB0E21C52163ECCE89B47AAD1C22FB2E69B5A554)

### Inspector双向预览

支持ets文件与预览器的双向预览。使用时，点击预览器界面图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ImzAcJ7nRGaVEnw5g8-IGw/zh-cn_image_0000002810523928.png?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4ABBCF319B2E31DB53FA144B81AE2B5B7ED470977709F0BDBC25E8CD7DF2943)开启双向预览功能。

开启双向预览功能后，支持代码编辑器、UI界面和组件树之间的联动：

1. 选中预览器界面中的组件，组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。

2. 选中布局文件中的代码块，预览器界面将高亮显示，组件树上的组件节点将呈现被选中的状态。

3. 选中组件树中的组件，对应的代码块和预览器界面将高亮显示。

4. 在预览界面，通过组件的属性面板修改可修改的属性或样式。预览界面的修改会自动同步到代码编辑器中，并实时刷新预览器界面。代码编辑器中的源码修改也会实时刷新预览器界面，并更新组件树信息及组件属性。

效果如图3所示：

**图3** Inspector双向预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/2rrbZLIdRe6Auvo9PaeMog/zh-cn_image_0000002838483861.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF63B04A9F909141336A097A494CFCA99251F28FC6FF4E347E3FEEB3D541B335)

## 组件预览

ArkTS应用/元服务支持组件预览功能。组件预览通过在自定义组件前添加[@Preview装饰器](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-previewer#preview装饰器)装饰器实现。在单个源文件中，最多可以使用10个@Preview装饰自定义组件。启动方式：

* 当组件被@Entry和@Preview装饰时，点击右侧侧边栏的Previewer按钮，启动页面预览，页面加载成功后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/RQM4tr9nT6uYzRK2G_w4cw/zh-cn_image_0000002810523926.png?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=7666256A91F6AB507237A34651B68E1484BF1BF44940EE57975F8BCAA9C7D731)，切换到组件预览。
* 当组件仅被@Preview装饰时，点击右侧侧边栏的Previewer按钮，则默认为组件预览。

组件预览时，使用@Preview装饰器的默认属性（请参考[PreviewParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-previewer#previewparams9)）进行效果显示。可以通过设置@Preview的参数，指定预览设备的相关属性，包括设备类型、屏幕形状等。

@Preview的使用参考如下示例：

```ts
@Entry
@Preview
@Component
struct ComponentPreviewOne {
  build() {
    Column() {
      Text('this is component previewer One')
        .height(80)
        .fontSize(30)
      // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件
      Image($r('app.media.startIcon'))
        .height(300)
        .width(300)
    }
  }
}

@Preview
@Component
struct ComponentPreviewTwo {
  build() {
    Column() {
      Text('this is component previewer Two')
        .height(80)
        .fontSize(30)
        .fontColor(Color.Pink)
      // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件
      Image($r('app.media.startIcon'))
        .height(300)
        .width(300)
    }
  }
}
```

效果如图4所示：

**图4** 组件预览效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/TT7mNSbOSqGURKGY9bbjCw/zh-cn_image_0000002810363934.png?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=E75DE6291C270A67A3E590455A40F60E7BC006C0D641FCDC1C75860E509ECCD4)

## 动态修改分辨率

同一个应用/元服务可以运行在多个设备上，因不同设备的屏幕分辨率、形状、大小等不同，开发者需要在不同的设备上查看应用/元服务的UI布局和交互效果。预览支持动态修改分辨率，方便开发者随时查看不同设备上的页面显示效果。启动方式：启动页面预览后，点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/bhI--H4cQFOz01Se0tEBjA/zh-cn_image_0000002838523831.png?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CC1D8CE7A4F96456FDCFBC4E296E7EBA09E75C0A7AD90C572B0C1B32A4CA87C)，即可拖动页面选中框动态修改当前设备的屏幕大小。

效果如图5所示：

**图5** 动态修改分辨率效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/ZG5PZZcqQoez3STeMN92WQ/zh-cn_image_0000002810523930.gif?HW-CC-KV=V1&HW-CC-Date=20261218T083432Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB75FC4452CF0BBAB95942BDD7343E03F2C7D933C0614889C59AE398B724422)

