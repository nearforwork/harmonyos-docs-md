# 新建元服务卡片

1. 在元服务中新建一张卡片。
   * 在"**Project** "窗口，在"**entry** "模块目录右键选择"**New > Service Widget > Dynamic Widget** "，进入卡片模板选择界面，如下图所示：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/4sgmnTTQQc6g9KxSH49szw/zh-cn_image_0000002714364606.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1433B30DCC04535B3A91BDB541C4F6BD3F80FF345484EA0F8A47AE8700DE6222 "单击放大")


   * 选择"**Hello World** "卡片模板，点击"**Next** "，进入卡片配置页面：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/7EbOFO41TU2ZBIJ68ix5MA/zh-cn_image_0000002743963505.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7860E37C3C4AAB436B02FA72ADFAC9D6B279947B461954FC5F0DE0D1A09ECB62 "单击放大")
     * **Service widget name**：卡片的名称，在同一个应用/服务中，卡片名称不能重复，且只能包含大小写字母、数字和下划线。
     * **Display name**：卡片预览面板上显示的卡片名称。仅API 11 及以上Stage工程支持配置该字段。
     * **Description**：卡片的描述信息。
     * **Language** ：界面开发语言，可选择创建ArkTS/JS卡片。 说明
       >
       > 元服务只支持ArkTS卡片，不支持JS卡片。
     * **Support dimension**：选择卡片的规格。部分卡片支持同时设置多种规格。首次创建服务卡片时，将默认生成一个EntryCard目录，用于存放卡片快照。
     * **Default dimension**：在下拉框中可选择默认的卡片。
     * **Ability name**：选择一个挂靠服务卡片的Form Ability，或者创建一个新的Form Ability。
     * **Module name**：卡片所属的模块。


   * 卡片配置信息保持默认设置即可，点击"**Finish**"完成元服务默认卡片的新建。
2. 在默认卡片的UI页面中添加按钮，并为按钮添加动画效果。

   删除"**WidgetCard.ets**"文件中默认生成的卡片代码，新增如下示例代码：

   ```screen
   @Entry
   @Component
   struct WidgetCard {
     @State x: number = 1
     @State y: number = 1

     build() {
       Column() {
         Button('Click to enlarge')
           .onClick(() => {
             this.x = 1.1
             this.y = 1.1
           })
           .scale({ x: this.x, y: this.y })
           .animation({
             curve: Curve.EaseOut,
             playMode: PlayMode.AlternateReverse,
             duration: 200,
             onFinish: () => {
               this.x = 1
               this.y = 1
             }
           })
       }
       .padding('10vp')
       .width('100%')
       .height('100%')
       .justifyContent(FlexAlign.Center)
     }
   }
   ```

3. 卡片动画效果预览。

   打开WidgetCard.ets文件，单击预览器中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/jZwZ94jDTm6lFI9czB2OVA/zh-cn_image_0000002714524568.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=32648DC7C1B7782FAAEBA7A3904268AECEC00A4B11C247527BAC1E2B97CCA8F8)按钮进行刷新。效果如下图所示：

   **图1**卡片按钮点击动画效果   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/OOAEogn9RcOqkSDW85tUEQ/zh-cn_image_0000002744123477.gif?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=550C4E756FBE3AD52B67BFC593178160880EFF0FCA0EB984A798C8B81EB6D468 "单击放大")
4. 实现点击卡片跳转到首页，从而进入元服务。在卡片中添加如下示例代码，实现点击卡片空白处即可进入元服务。

   ```screen
   @Entry
   @Component
   struct WidgetCard {
     @State x: number = 1
     @State y: number = 1

     build() {
       Column() {
         Button('Click to enlarge')
           .onClick(() => {
             this.x = 1.1
             this.y = 1.1
           })
           .scale({ x: this.x, y: this.y })
           .animation({
             curve: Curve.EaseOut,
             playMode: PlayMode.AlternateReverse,
             duration: 200,
             onFinish: () => {
               this.x = 1
               this.y = 1
             }
           })
       }
       .padding('10vp')
       .width('100%')
       .height('100%')
       .justifyContent(FlexAlign.Center)
       .onClick(() => {
         postCardAction(this, {
           "action": 'router',
           "abilityName": 'EntryAbility',
           "params": {
             "message": 'router test'
           }
         });
       })
     }
   }
   ```

5. 当需要替换元服务卡片的快照图片时，将"**EntryCard > entry > base > snapshot > widget-2x2.png** "替换成自定义的卡片快照效果图片：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/U44btV3WRbWxc5Kae4PkGA/zh-cn_image_0000002714364604.png?HW-CC-KV=V1&HW-CC-Date=20261214T074730Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC5626B9C2090E5AC660D91CB1CD67ECA652F09979F4549F02229A1C1912855B)

