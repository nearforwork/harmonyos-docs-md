# UI预览

DevEco Studio为开发者提供了UI预览功能，方便查看UI效果并随时调整页面布局。预览支持页面预览和组件预览。图1中左侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/PYXLVB5SQg2tr6KcJXwctQ/zh-cn_image_0000002805985450.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=207DA53E01C7EB313868038C4ED814C32C2972CF1E38876D8465F73F96247F0C)表示页面预览，右侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/xbxUhaDSQCC7V07YUTpbMA/zh-cn_image_0000002834465137.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC7A14C38A6B80C587C096D314333664002AD5666F35FA58073169E112411479)表示组件预览。
> 说明
>
> 操作系统和真机设备的差异可能导致预览效果与真机效果不同。预览效果仅作参考，实际效果以真机为准。

**图1** 预览图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/A-p_B5rTSFiNQ2I6tzC1Kw/zh-cn_image_0000002806145388.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=2369D024BF95C7F06B0E98D30AEFC4D2E51907917EC50C75FC1669ED39A53957)

## 页面预览

ArkTS应用/元服务均支持页面预览。页面预览通过在工程的ets文件中，给自定义组件添加[@Entry](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-create-custom-components#entry)装饰器，即可以查看当前UI页面效果。

* 启动方式：选中需要预览的ets页面，点击右侧侧边栏的Previewer按钮，启动页面预览。

* 热加载：在启动页面预览的前提下，添加、删除或修改UI组件后，通过Ctrl+S保存，预览器会同步刷新预览效果，无需重新启动预览。

* 路由能力：支持通过路由能力进行页面切换查看其他页面预览效果。

在页面预览的基础上，提供了极速预览和Inspector双向预览两种特性。下面将详细说明这两种特性。

### 极速预览

支持在修改组件的属性时，无需使用Ctrl+S进行保存，可以直接观察到修改后的预览效果。极速预览默认开启，若需关闭，点击预览器右上角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/a3yYZ7ZfTiGXdLPRVVH9aA/zh-cn_image_0000002834385145.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=6901ED0D0EF953EA541233CA685046F9C80BD8F1499F684A879133D2D3425E9A)即可。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/xVAO6WM6TLSur2gwphz6Ng/zh-cn_image_0000002805985452.gif?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=571339BD6B948D41840D65EA0FFC180A66B8D24A1C368C766EAE16A44FBEAC53)

### Inspector双向预览

支持ets文件与预览器的双向预览。使用时，点击预览器界面图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/139d6VVzRdGyXNtdTYOW3g/zh-cn_image_0000002834465139.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9BC1FF76809CF08A072B8CD1EBB3D9C40359C9688999F9189B988638737B988)开启双向预览功能。

开启双向预览功能后，支持代码编辑器、UI界面和组件树之间的联动：

1. 选中预览器界面中的组件，组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。

2. 选中布局文件中的代码块，预览器界面将高亮显示，组件树上的组件节点将呈现被选中的状态。

3. 选中组件树中的组件，对应的代码块和预览器界面将高亮显示。

4. 在预览界面，通过组件的属性面板修改可修改的属性或样式。预览界面的修改会自动同步到代码编辑器中，并实时刷新预览器界面。代码编辑器中的源码修改也会实时刷新预览器界面，并更新组件树信息及组件属性。

效果如图3所示：

**图3** Inspector双向预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/VXudjBprTKiMwVbGRKnvpQ/zh-cn_image_0000002806145390.gif?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=02B97ECEE9B93E0F1B647FC32BAF3CF8A0B3C0CB4D681DA73D52D198C236EE1C)

## 组件预览

ArkTS应用/元服务支持组件预览功能。组件预览通过在自定义组件前添加[@Preview装饰器](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-previewer#preview装饰器)装饰器实现。在单个源文件中，最多可以使用10个@Preview装饰自定义组件。启动方式：

* 当组件被@Entry和@Preview装饰时，点击右侧侧边栏的Previewer按钮，启动页面预览，页面加载成功后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/6RSn2RL8Q8WL55Xja3DVDg/zh-cn_image_0000002834465137.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDF684C061CAA182E100C55B87E585AEDDFCB91B23D5A0E3B7FADB26E3821B48)，切换到组件预览。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/GPG22kyTT0S47eLqEcuctQ/zh-cn_image_0000002834385147.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AF8FB548AC6BCE30D97A92C97D2849171183E384B30DCEFAE7CDBBC928F4466)

## 动态修改分辨率

同一个应用/元服务可以运行在多个设备上，因不同设备的屏幕分辨率、形状、大小等不同，开发者需要在不同的设备上查看应用/元服务的UI布局和交互效果。预览支持动态修改分辨率，方便开发者随时查看不同设备上的页面显示效果。启动方式：启动页面预览后，点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/C31C-As8SbWnTXstavtwtg/zh-cn_image_0000002805985454.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=D67D2FA977BBF5645B32F0B19987D8028C257816FBE4BE208B4D4070A170CD28)，即可拖动页面选中框动态修改当前设备的屏幕大小。

效果如图5所示：

**图5** 动态修改分辨率效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/6-Lk7xktQnipPpAD3jBkUQ/zh-cn_image_0000002834465141.gif?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BF7D2836819A481A47A1C5593FB15E364592E53C445A76DA2813D342AC83993)

