# UX样式或效果的变更

## bindContentCover动效参数变更

**变更原因**

为满足应用诉求和UX规格，全模态动效参数改为与半模态一致。

**变更影响**

此变更涉及应用适配。

变更前，全模态动效参数为interpolatingSpring(velocity:n, mass:1, stiffness:100, damping:20)，动效时长约为1200ms。

变更后，全模态动效参数为interpolatingSpring(velocity:n, mass:1, stiffness:328, damping:36)，动效时长约为800ms。

**起始API Level**

11

**变更的接口/组件**

bindContentCover组件

**适配指导**

默认行为变更，应注意变更后的默认效果是否符合开发者预期，如不符合则自定义修改效果控制变量以达到预期。可通过[transition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-universal-attributes-modal-transition-V5#contentcoveroptions)接口自定义动效。

## DatePickerDialog显示时间时分割线延长

**变更原因**

修正视觉效果以获得更好的用户体验。

**变更影响**

此变更涉及应用适配。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/ShbKoWxBQIORJqclqChCTQ/zh-cn_image_0000002013930409.jpg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFB05E1CF0BFD905A849F93D4B8941D4D1FB0AF5D113C9D5945E9B8BD02C380A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/nZYK9t_IRL-htVVKxpA5fA/zh-cn_image_0000002014049893.jpg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED6D0618EC26A2F5AD8F47CB23A1B3C9B14C8343A70B51E11646E4570298E420)|

**起始API Level**

12

**变更的接口/组件**

涉及的组件：DatePickerDialog。

**适配指导**

默认行为变更，无需适配。

## 子窗显示的Toast不响应返回事件

**变更原因**

按照业界惯例，Toast默认不会响应返回手势事件，当前子窗下的Toast会响应返回事件，不符合规范。

**变更影响**

此变更涉及应用适配。

变更前：Toast会响应返回手势，Toast消失。

变更后：Toast不会响应返回手势，Toast不消失，返回手势事件传递到页面其他组件。

**起始API Level**

9

**变更的接口/组件**

promptAction.showToast

**适配指导**

默认行为变更，应注意后续不支持通过返回手势退出toast。

## 带按钮的气泡样式变更

**变更原因**

popup的按钮文本过长时，布局显示异常。

**变更影响**

此变更涉及应用适配。

|变更前|变更后|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|按钮文本的最大行数没有限制，按钮内容会相互交叉|最多可显示两行文本，文本逐渐缩小到9vp，仍然超长"..."省略|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/4yeyqsyHTViZov9_3MzfBg/zh-cn_image_0000001977570030.jpeg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0EEF1BD9FA4B0660CECADEF1B1A771873399573634A931E0A005573B4C971DC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/bBjn0U6ZR_m82ekVoQSsRA/zh-cn_image_0000001977410302.jpeg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B5A544E00D1AEBF96D84355CD47247059CBBAB236C0121C6ACF2DEC6DF8FDF4)|

**起始API Level**

7

**变更的接口/组件**

bindPopup

**适配指导**

默认效果变更，无需适配。

## 半模态挡位内容经过开发者动态改变后，挡位索引默认为0

**变更原因**

为解决半模态拖动到悬浮窗时半模态需保持拖拽后的挡位，引入该体验问题，需要修复引入的问题。

**变更影响**

此变更涉及应用适配。

变更前：半模态经过手指拖拽并且在开发者动态改变挡位后，因挡位索引保持为手指拖拽的索引，半模态刷新成新挡位数组对应索引的高度。

变更后：半模态挡位内容在开发者动态改变后，挡位索引标记为0，半模态刷新成开发者设的新挡位数组第一位的高度。

|变更前(点击Button)|变更后(点击Button)|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/O8Bi0RkNTSOXaAUiLP1Efg/zh-cn_image_0000002013930413.gif?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=391B638C2B5BF3EB4ADA1A72A9D9AA914721C2C846C1C532D00A361293EA631B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/jbzy-PjDSJ6Nvx4Cet9RQw/zh-cn_image_0000002014049897.gif?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E255F5D545DAB16FB695183392D7B67AF86B87421FB821101D428156824BE658)|

**起始API Level**

10

**变更的接口/组件**

detents接口/BindSheet组件

**适配指导**

默认行为变更，应注意变更后的行为是否对整体应用逻辑产生影响。

## Toast样式变更

**变更原因**

Toast文本有两行时，有概率出现文本居中显示，不符合规范，规范为Toast多行显示时，需左对齐显示。

**变更影响**

此变更涉及应用适配。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|文本居中显示|文本左对齐显示|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/A2VHqdMIQJa2M0DpAXz-vw/zh-cn_image_0000001977570034.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C800A1F8CFD22A12E1A950C39E422B9B7944F9E7ADA33CBF06458C751453B3D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/NZfnB5wjTj2hOV_JmDir7A/zh-cn_image_0000001977410306.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EEF26E3A4650ED48A1A4F66E69E1B6CB03A1EDDAB94BDC59CF094A173D181CA)|

**起始API Level**

9

**变更的接口/组件**

promptAction.showToast

**适配指导**

默认效果变更，无需适配。

## 高级组件ComposeListItem右边按钮OperateItem类型为arrow或者arrow+text时，在没有配置action的时候，不需要单独响应点击效果，应显示全局的按压效果

**变更原因**

高级组件ComposeListItem整个组件分为左右两部分，左边是内容区，右边是按钮操作区。现在问题是右边操作区按钮的OperateItem类型为arrow或者arrow+text时，在没有提供action的时候，会单独响应点击效果，预期不应该显示的；需要修改为在没有提供action的时候，右侧操作区不应该响应单独点击效果，而是整个组件响应按压效果。

**变更影响**

此变更涉及应用适配。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|右侧操作区OperateItem类型为arrow或者arrow+text时，没有提供action，右侧操作区单独响应了阴影效果。|右侧操作区OperateItem类型为arrow或者arrow+text时，没有提供action，整个组件响应了阴影效果。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/qkh5RfWxS3iGHif5-XwUUA/zh-cn_image_0000002013930417.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2913489A43B0FF6E0305A29BA229B0A9001156E4BCBBA5B6021B5AE854D3F7A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/tungu5i9TQmdt2te_66nbw/zh-cn_image_0000002014049901.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=60594AC0D1718CD5F7D260862192A17B8C95401937BC69E69ED0E439B2DE9820)|

**起始API Level**

11

**变更的接口/组件**

高级组件ComposeListItem组件

**适配指导**

默认行为变更，无需适配。

## Navigation分割线触摸直接响应

**变更原因**

基于UX人因规格，区隔拖拽和滑动体验，针对分割线的拖拽行为进行时延显示调整。

**变更影响**

此变更涉及应用适配。

变更前：手指需长按500ms，Navigation的分割线才可响应滑动。

变更后：手指触摸Navigation的分割线可立即响应滑动。

**起始API Level**

9

**适配指导**

默认行为变更，无需适配。

## BindContextMenu上下文菜单内容可滚动时快滑不再关闭菜单

**变更原因**

BindContextMenu上下文菜单选项过多会出现滚动条，此时手指快速滑动菜单选项，该行为不会上下滚动菜单选项，而是自动关闭菜单，影响用户体验。

**变更影响**

此变更涉及应用适配。

变更前：上下文菜单无论是否有滚动条时，手指快速滑动菜单选项均会自动关闭菜单。

变更后：上下文菜单选项没有滚动条时，手指快速滑动菜单选项会自动关闭菜单；上下文菜单选项过多出现滚动条时，手指快速滑动菜单选项只会上下滚动菜单选项，不再主动关闭菜单。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/8hKJJeUtTlizeyDU7y5jRg/zh-cn_image_0000001977570038.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=C45C77A7C9A485F82CE12DE66A96E0431C21F5691652154D870445696E400142)

**起始API Level**

8

**变更的接口/组件**

Menu组件的BindContextMenu接口

**适配指导**

默认行为变更，无需适配。

## Menu组件箭头离宿主节点默认安全边距变更

**变更原因**

带箭头菜单离宿主节点过远，变更后效果更佳。

**变更影响**

|变更前箭头离宿主节点16vp|变更后箭头离宿主节点8vp|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/Am0Xp5eLQYKJj4-LxZDDOQ/zh-cn_image_0000001977410310.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=987CB5F2F8DDA23E234A19D8586C7902DF30D28ADE87D204C565E97617EBAC27)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/2By-DnpnTOyZtYAYsBxBJA/zh-cn_image_0000002013930421.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9E761D0E561D9F46E52EF9DF626F6BF2AAAF24F2271ECE5EE7FB4246E5AE7CA)|

**起始API Level**

10

**变更的接口/组件**

Menu组件。

**适配指导**

带箭头菜单离宿主节点的默认安全距离变小，若需要更大的间距，可设置菜单的offset进行调整。

## MenuItemGroup嵌套MenuItem且MenuItem设置margin top或者bottom时，布局效果变更

**变更原因**

MenuItemGroup高度没有加上MenuItem的margin高度，布局错乱，变更后布局正常。

**变更影响**

示例代码：

```ts
@Entry
@Component
struct Index {
  build() {
    Row() {
      Button("菜单1").bindMenu(this.TestMarginTop())
    }
  }

  @Builder
  TestMarginTop() {
    Menu() {
      MenuItemGroup() {
        MenuItem({content:"第一个"}).margin({top:20, bottom:20}).borderWidth(2).borderColor(Color.Black)
        MenuItem({content:"第二个"}).margin({top:20}).borderWidth(2).borderColor(Color.Black)
        MenuItem({content:"第三个"}).margin({bottom:20}).borderWidth(2).borderColor(Color.Black)
        MenuItem({content:"第四个"}).borderWidth(2).borderColor(Color.Black)
      }
    }
  }
}
```

|变更前布局错乱|变更后布局正常|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/BlPJzQciTBSYlm5T-rZJSQ/zh-cn_image_0000002014049905.jpg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2A2A275E571122830A4F05C10ADB9849B6A28C2C30B1145D8E14DC14C705581)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/wBtNphhjQvClanwapfPewg/zh-cn_image_0000001977570042.jpg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D023D90609C059BFB8AAD568A3D93DCDA0E32C81D51FF03CD9C35BB9FBB2D9A7)|

**起始API Level**

7

**变更的接口/组件**

Menu组件。

**适配指导**

菜单布局效果变更，应用无需适配。

## Menu中MenuItem全部设置margin后，左右边距布局效果变更

**变更原因**

Menu中MenuItem全部设置margin后，左右边距不对称，变更后左右对称。

**变更影响**

示例代码：

```ts
@Entry
@Component
struct Index {
  build() {
    Column() {
      Text('click for Menu')
        .fontSize(20)
        .margin({ top: 20 })
        .bindMenu(this.TestMenuItemMarginLeftAndRight)
    }
    .height('100%')
    .width('100%')
  }

  @Builder
  TestMenuItemMarginLeftAndRight() {
    Menu() {
      MenuItem({content:"这是menuitem1"}).margin(10).borderWidth(1)
    }
    .borderWidth(2)
    .borderColor(Color.Red)
    .width(200)
  }
}
```

|变更前边距不对称|变更后左右对称|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/rEgXXm-LTQ2sXFGMxCOQlg/zh-cn_image_0000001977410314.jpg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=C81F45A4FB24A2D15365A85BF9C7723BE032F409B430203717490C0229E5AC0D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/X8Zl8uk8Q6Ct9R_GYmb4tQ/zh-cn_image_0000002013930425.jpg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=597C5772F22FF8257A4D420436E92F8A47BDA8B51449EB48BCB476ADE23FE204)|

**起始API Level**

7

**变更的接口/组件**

Menu组件。

**适配指导**

菜单布局效果变更，应用无需适配。

## 菜单避让手机挖孔变更

**变更原因**

开发者在应用侧的module.json5中配置开启避让手机挖孔时，菜单未避让挖孔。

```json
{
    "module": {
        "metadata": [
            {
                "name" : "avoid_cutout",
                "value": "true",
            }
        ]
    }
}
```

**变更影响**

此变更涉及应用适配。

变更前：竖屏时菜单默认避让挖孔；横屏时，应用配置开启避让手机挖孔，菜单不会避让挖孔。

变更后：竖屏时菜单默认避让挖孔；横屏时，应用配置开启避让手机挖孔，菜单会避让挖孔。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/hl6luiuNQI-vPdBMgIWLNg/zh-cn_image_0000002014049909.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EC977E74544CF199F9B27E0537F4BCE041D5EFD128AEE3902CB4C77D197C920)

**起始API Level**

* Menu组件BindMenu：7
* Menu组件BindContextMenu：8

**变更的接口/组件**

Menu组件的BindMenu

Menu组件的BindContextMenu

**适配指导**

默认行为变更，无需适配。

## TimePickerDialog标题高度变更

**变更原因**

修正视觉效果以获得更好的用户体验。

**变更影响**

此变更涉及应用适配。

变更前：标题高度为46vp。

变更后：标题高度为56vp。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/5ZxmxSrgS_6V2mbXQuMpSg/zh-cn_image_0000001977570046.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=09501F5AB320B7F39D45AADF9765BF85F75927E14BA920C09AD8650D36098633)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/rmR9O93xRv2HnT7UO9d6RQ/zh-cn_image_0000001977410318.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=0135350089C98972EF59CBF7DD23F9A4753EA9615DC63D1C9D55F6BB44BE4B10)|

**起始API Level**

8

**变更的接口/组件**

TimePickerDialog组件。

**适配指导**

默认行为变更，无需适配。

## SubMenu避让底部导航条距离变更

**变更原因**

Menu避让能贴近底部导航条，而SubMenu避让位置无法贴近底部导航条，视觉效果不好。

**变更影响**

此变更涉及应用适配。

变更前：SubMenu避让底部导航条之后避让了一个固定高度的padding。

变更后：SubMenu仅避让底部导航条，不额外添加固定高度的padding。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/0RKkC29_Q1KnmfFHiXegig/zh-cn_image_0000002013930429.jpg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4001010C9EE38D409C694B7063686B0FABD179F53B376E0F322231242FF19AF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/YspvRXsNRvaxZvXNYv1p_w/zh-cn_image_0000002014049913.jpg?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=04A3F6381895DF5E0A0BDDFC263C425C47A641D7561E08E4812028885F0D75D0)|

**起始API Level**

7

**变更的接口/组件**

Menu组件。

**适配指导**

默认行为变更，无需适配。

## MenuItem组件禁用状态下字体颜色变更

**变更原因**

MenuItem设置enable为false时, 组件将处于禁用状态，此时字体颜色为默认的灰色，开发者设置的字体颜色将不会生效。

**变更影响**

此变更涉及应用适配

变更前：MenuItem设置enable为false时，无论开发者是否设置字体颜色，组件禁用状态下的字体颜色均为默认字体颜色 * 不透明度40%。

变更后：MenuItem设置enable为false时，若开发者未设置字体颜色，则组件禁用状态下的字体颜色为默认字体颜色 * 不透明度40%；若开发者设置了字体颜色，则组件禁用状态下的字体颜色为自定义字体颜色 * 不透明度40%；

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/j-pBietVQ8Oha2Ce6UyR_Q/zh-cn_image_0000001977570050.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=72BAF6398C31FB44994B764C4C2E36FEE18E5A1D38D64822481CF07E2836476B)

**起始API Level**

9

**变更的接口/组件**

MenuItem组件。

**适配指导**

默认行为变更，无需适配。

## Menu、Toast修改阴影参数

**变更原因**

当前Menu、Toast组件阴影不明显，背景颜色和组件颜色接近时，区分度不高。

**变更影响**

此变更涉及应用适配。

|变更前阴影|变更后阴影|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/x1mpoRCPTtashSwUo_-QIQ/zh-cn_image_0000001977410322.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=78354EF657A3407B1C3C1F3A5E044D1448F97C4EBE81D4AD7BE7569C2ABC1CA1)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/u1tesZdwSNabTRDpHCVvyg/zh-cn_image_0000002013930433.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=03D8B5A5521BA1C6776B68E9B9D8B9DAFB4E8951A937BC73C08C78596A721037)|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/WBYFDyV5SlW28PcJPyUWUA/zh-cn_image_0000002014049917.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=19E1164AE3DB8E68433E1BD442B8061B6893D92CB25B2433356A3301F9257D7E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/GlcidWxYQ0md9wcU_JCw4w/zh-cn_image_0000001977570054.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F019A77305B294203270AD35B1A10EE7B88BCFDD4C2507BE9A6C5921DE1D98EF)|

**起始API Level**

* Menu组件的BindMenu：7
* Menu组件的BindContextMenu：8
* Toast组件的ShowToast：9

**变更发生版本**

从OpenHarmony SDK 5.0.0.35开始。

**变更的接口/组件**

Menu组件的BindMenu接口

Menu组件的BindContextMenu接口

Toast组件ShowToast接口

**适配指导**

默认效果变更，无需适配。

## Scroll、List、Grid、WaterFlow组件scrollBarColor接口变更

**变更原因**

统一Scroll、List、Grid、WaterFlow组件scrollBarColor接口在设置负数时的行为。

**变更影响**

此变更涉及应用适配。

变更前，Scroll组件scrollBarColor接口设置负数时按默认值0x66182431处理，List、Grid、WaterFlow组件scrollBarColor接口设置负数时按黑色0xFF000000处理。

变更后，Scroll、List、Grid、WaterFlow组件scrollBarColor接口设置负数时按无符号整数对应的ARGB颜色处理。

**起始API Level**

7

**变更的接口/组件**

Scroll、List、Grid、WaterFlow组件scrollBarColor接口

**适配指导**

默认行为变更，无需适配。

## 手机横屏及其他设备，上下文菜单placement变更

**变更原因**

手机横屏及其他设备场景，布局计算未按照用户设置的placement进行，导致显示异常。变更后布局效果符合预期。

**变更影响**

此变更涉及应用适配。

变更前：手机横屏及其他设备，布局计算基于默认的Placement.BOTTOM_RIGHT进行，导致上下文菜单大小、位置异常。

变更后：手机横屏及其他设备，布局计算基于用户设置的placement进行，当用户未设置placement时，使用默认的Placement.BOTTOM_RIGHT进行，最终布局效果符合预期。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/kolKZRWKQFekyTjtxg9YmQ/zh-cn_image_0000001977410326.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A56AEAC41CC5343C16638BD2570C890697B19045FC5D42762BE4CDAFA37BD9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/Pz3qFAwVQemmevQoTzJJjg/zh-cn_image_0000002013930437.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B72468F79CA4D3E609A51FA6CDBD67DADBCDA01670A0CDB0FBA6D1C2B62E038)|

**起始API Level**

8

**变更的接口/组件**

bindContextMenu的placement属性。

**适配指导**

默认行为变更，无需适配。

## Toggle/Switch按压反馈样式变更

**变更原因**

UX规范变更

**变更影响**

变更前：Toggle/Switch有按压反馈，点击时会有按压效果。

变更后：去除Toggle/Switch按压反馈，点击时无按压效果。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/PT07fBYAQQOUaaCuq7VTxA/zh-cn_image_0000002014049921.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8B674EEA70593B1B918F5D3A985BBD4579A6C9B547F0D5FD76C286576EC9221)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/6D0KvIQrT-KzdO8XUqgqWw/zh-cn_image_0000001977570058.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE8CB275974293E0301F16EA6D3BD013F1C46181F76E3FE48B6050D3C6B4F0B5)|

**起始API Level**

8

**适配指导**

按压显示效果变化，无需适配。

## Tabs组件的页签可滚动且为非子页签样式时增加页签默认切换动效

**变更原因**

快速连续切换页签时，页签产生跳变现象，视觉效果不佳。

**变更影响**

变更前：Tabs组件的barMode为BarMode.Scrollable，TabContent组件的tabBar为子页签样式时有默认切换动效，即切换页签后，选中页签执行动画平移至tabBar中间位置。但非子页签样式时无默认切换动效，即切换页签后，选中页签立即跳变至tabBar中间位置。

变更后：Tabs组件的barMode为BarMode.Scrollable，TabContent组件的tabBar为任意页签样式时均有默认切换动效，切换动效的时长为Tabs组件的animationDuration属性值。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ILsKK2EqScq4zdjZ9qZl1g/zh-cn_image_0000001977570062.gif?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=88620E127BCD5EB15FA7F4659EDC44455BB0C52CCE476CD1CA668E7FBF87BAC3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/K6LrxqRxTXCFcj-z2TF99A/zh-cn_image_0000001977410334.gif?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E61BBD4FDDD2C48A462AD72336D2BC2CA50819C25065F2578ABDF1074718844A)|

**起始API Level**

7

**变更的接口/组件**

Tabs组件

**适配指导**

若希望关闭页签的默认切换动效，可设置Tabs组件的animationDuration属性值为0，但同时TabContent页面的默认切换动效也会被关闭。示例代码如下：

```ts
@Entry
@Component
struct TabsSample {
  @State currentIndex: number = 0;

  @Builder TabBuilder(index: number, name: string) {
    Text(name)
      .fontColor(this.currentIndex === index ? Color.White : Color.Black)
      .fontSize(this.currentIndex === index ? 18 : 16)
      .fontWeight(this.currentIndex === index ? 500 : 400)
      .textAlign(TextAlign.Center)
      .width(100)
      .height(48)
      .margin({ left: 4, right: 4 })
      .backgroundColor(this.currentIndex === index ? '#007DFF' : '#F1F3F5')
      .borderRadius(24)
  }

  build() {
    Column() {
      Tabs({ index: this.currentIndex }) {
        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#00CB87')
        }.tabBar(this.TabBuilder(0, 'green'))

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#007DFF')
        }.tabBar(this.TabBuilder(1, 'blue'))

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#FFBF00')
        }.tabBar(this.TabBuilder(2, 'yellow'))

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#E67C92')
        }.tabBar(this.TabBuilder(3, 'pink'))
      }
      .height(300)
      .barMode(BarMode.Scrollable, { margin: 16 })
      .fadingEdge(false)
      .animationDuration(0)
      .onChange((index: number) => {
        this.currentIndex = index
      })
    }.width('100%')
  }
}
```

## Popup（气泡组件）UX样式变更

**变更原因**

Popup（气泡组件）UX样式不符合规范

**变更影响**

此变更涉及应用适配。

变更前：

1、按钮与文本左侧没有对齐

2、按钮上方与文本下方间距不足8vp

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/GbTFVRKqSjSk5KtFd0186w/zh-cn_image_0000002013930445.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=10B0381D0DF5C5408D1DB96F01A16B61CB832A45BBA5DEA5BEC2336ED7856871)

变更后：

1、按钮与文本左侧对齐

2、按钮上方与文本下方间距8vp

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/1-TxGvVWT5ysR3IcwT0_cw/zh-cn_image_0000002014049929.png?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA6116942505B96696C55AD61EEEC7404EE48792BF2145C71090ABFB963CC2F3)

**起始API Level**

11

**变更的接口/组件**

Popup（气泡组件）

**适配指导**

默认效果变更，无需适配，但应注意变更后的默认效果是否符合开发者预期，如不符合则应自定义修改效果控制变量以达到预期。

## Contextmenu组件hoverScale接口过渡动效默认行为变更

**变更原因**

UX规格变更。

**变更影响**

此变更涉及应用适配。

变更前：

1. 需长按800ms后，组件截图做600ms缩放动效，然后切换自定义预览图, 切换时使用弹簧动效。
2. hoverScale与scale接口组合使用时，整个动效流程生效的缩放动效的参数为 hoverScale From -> scaleFrom -> scaleTo。
3. hoverScale动效过程中不支持打断动效。
4. hoverScale动效过程中，组件截图与预览图切换时，组件截图和预览图做相反的透明度动效。

变更后：

1. 需长按250ms后，组件截图做200ms缩放动效，然后切换自定义预览图, 切换时弹簧动效速度较之前版本变快。
2. hoverScale与scale接口组合使用时，整个动效流程生效的缩放动效的参数为 hoverScaleFrom -> hoverScaleTo -> scaleTo。
3. hoverScale动效过程中，在组件截图缩放动效的200ms可以点击空白处取消动效，并以弹簧动效返回原始状态。
4. hoverScale动效过程中，组件截图切换预览图时，组件截图不做透明度变化动效，仅预览图做透明度动效。

|变更前|变更后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/6lzJRkPISheEAXu2DEYEwg/zh-cn_image_0000002013930449.gif?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=B55A47272D5FDB7AA336A2160CD8CB15BC0635972AEF281299BD457F49A9803F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/HinF3AglTnuq2Si8vbeF1w/zh-cn_image_0000002014049933.gif?HW-CC-KV=V1&HW-CC-Date=20261203T083107Z&HW-CC-Expire=31536000000&HW-CC-Sign=716C2E6B3BC88F7E38B3AC9734E283F4727A10ECE2E1A95CD0B6DCE4D408CE13)|

**起始API Level**

12

**变更的接口/组件**

contextmenu的hoverScale接口

**适配指导**

默认行为变更，应注意变更后的行为是否对整体应用逻辑产生影响。

