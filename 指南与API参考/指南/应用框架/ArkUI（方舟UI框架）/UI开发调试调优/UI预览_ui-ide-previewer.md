# UI预览

DevEco Studio为开发者提供了UI预览功能，方便查看UI效果并随时调整页面布局。预览支持页面预览和组件预览。图1中左侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/wATvrIzkSLe8wNweN4uhng/zh-cn_image_0000002843777817.png?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FD9B22B694BE5D11280E0B0F59481E3759177B83A63A437A5615F43335641FD)表示页面预览，右侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/UNp83vJAR32s4V0JR8YXTQ/zh-cn_image_0000002815738028.png?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE5D1152D1AF9742778C69EBAD47B68069EC1997B823B761F2F2D954BD3ECEF5)表示组件预览。
> 说明
>
> 操作系统和真机设备的差异可能导致预览效果与真机效果不同。预览效果仅作参考，实际效果以真机为准。

**图1** 预览图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/TVsGeUCXR2G-KIUlpts3lw/zh-cn_image_0000002815578058.png?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DA0FF29D3BEED658895662BB646BD5CA4FA24C6535224AED889EFA70924C14C)

## 页面预览

ArkTS应用/元服务均支持页面预览。页面预览通过在工程的ets文件中，给自定义组件添加[@Entry](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-create-custom-components#entry)装饰器，即可以查看当前UI页面效果。

* 启动方式：选中需要预览的ets页面，点击右侧侧边栏的Previewer按钮，启动页面预览。

* 热加载：在启动页面预览的前提下，添加、删除或修改UI组件后，通过Ctrl+S保存，预览器会同步刷新预览效果，无需重新启动预览。

* 路由能力：支持通过路由能力进行页面切换查看其他页面预览效果。

在页面预览的基础上，提供了极速预览和Inspector双向预览两种特性。下面将详细说明这两种特性。

### 极速预览

支持在修改组件的属性时，无需使用Ctrl+S进行保存，可以直接观察到修改后的预览效果。极速预览默认开启，若需关闭，点击预览器右上角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/VaHMkrkASDis1N_tVB0yQQ/zh-cn_image_0000002843857801.png?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=897F89E7B7694C268E7AC351280FFA99F767F91EA3F30D5B735001692DBA3C36)即可。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/fR6ELf1tSmizhfI_bR9hSA/zh-cn_image_0000002843777819.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=F11F6FE307D5129CDF60404DD3CC7C7D5B1B6687702001444A325918D6F879EA)

### Inspector双向预览

支持ets文件与预览器的双向预览。使用时，点击预览器界面图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/BkV3jmJfQFS-4BgrX8Gnww/zh-cn_image_0000002815738030.png?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=098BCF4CFDB914106607F5135A804AC112B1BB594F66F6B61ED64F42541ABD8B)开启双向预览功能。

开启双向预览功能后，支持代码编辑器、UI界面和组件树之间的联动：

1. 选中预览器界面中的组件，组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。

2. 选中布局文件中的代码块，预览器界面将高亮显示，组件树上的组件节点将呈现被选中的状态。

3. 选中组件树中的组件，对应的代码块和预览器界面将高亮显示。

4. 在预览界面，通过组件的属性面板修改可修改的属性或样式。预览界面的修改会自动同步到代码编辑器中，并实时刷新预览器界面。代码编辑器中的源码修改也会实时刷新预览器界面，并更新组件树信息及组件属性。

效果如图3所示：

**图3** Inspector双向预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/OxEUJPDZR4G4HZVQ_UXXpg/zh-cn_image_0000002815578060.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=498C82D52932566BA99E7E90FC41E5445031DC5C404CE5FA8D02AD6B9017082D)

## 组件预览

ArkTS应用/元服务支持组件预览功能。组件预览通过在自定义组件前添加[@Preview装饰器](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-previewer#preview装饰器)装饰器实现。在单个源文件中，最多可以使用10个@Preview装饰自定义组件。启动方式：

* 当组件被@Entry和@Preview装饰时，点击右侧侧边栏的Previewer按钮，启动页面预览，页面加载成功后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/9w_K-Kw-QuGM-IaTmBgmPA/zh-cn_image_0000002815738028.png?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=D19CB06E4BBF9C685395F6572027D4885299D4B33D72EB7A56751DB18B1B84F5)，切换到组件预览。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/f8QnYEPdSseEshz-dQWr8Q/zh-cn_image_0000002843857803.png?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEB8B261EB18ABD47BD5690E4D75A8875B0172E7C76D54364F73787EEB9FA31B)

## 动态修改分辨率

同一个应用/元服务可以运行在多个设备上，因不同设备的屏幕分辨率、形状、大小等不同，开发者需要在不同的设备上查看应用/元服务的UI布局和交互效果。预览支持动态修改分辨率，方便开发者随时查看不同设备上的页面显示效果。启动方式：启动页面预览后，点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/epZpO2ibQsKtqjs2MUPU1Q/zh-cn_image_0000002843777821.png?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=24081E0BCAE6121A1D593FD423E82046D2602DAE934465C8F10237BD3B43802F)，即可拖动页面选中框动态修改当前设备的屏幕大小。

效果如图5所示：

**图5** 动态修改分辨率效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/em9iSyO5SxKAVXzHLpuqCA/zh-cn_image_0000002815738032.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101717Z&HW-CC-Expire=31536000000&HW-CC-Sign=62949DA6E21CD55695FE9ED95FEEF7B3B3BB975C1ABA825BD16524BE70B518C8)

