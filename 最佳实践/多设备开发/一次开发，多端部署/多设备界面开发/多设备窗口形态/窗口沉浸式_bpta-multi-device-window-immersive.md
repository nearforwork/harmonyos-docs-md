# 窗口沉浸式

## 概述

沉浸式模式是指通过减少无关元素的干扰，使应用界面更加专注于内容呈现，以提升用户体验的设计模式。典型应用的全屏窗口，其UI元素包括[状态栏](https://developer.huawei.com/consumer/cn/doc/design-guides/status-bar-0000001776775568)、应用界面和底部[导航条](https://developer.huawei.com/consumer/cn/doc/design-guides/navigation-0000001957075737)。其中，状态栏和导航条在沉浸式布局下称为避让区，避让区之外的区域称为安全区（如下图）。沉浸式页面开发通常通过将应用页面延伸至状态栏和导航条，达到以下目的：

* 视觉统一：应用页面与避让区（状态栏、导航条）色调统一，避免界面割裂，提供更好的视觉体验。

* 布局扩展：充分利用屏幕可视区域，使页面内容延伸到状态栏和导航条区域（即"安全区"之外的避让区），获得更大的布局空间。

* 沉浸体验：在游戏、视频等场景中隐藏系统元素，提供无干扰的全屏体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/wt2yQg6pRs-CaDzN75fHoA/en-us_image_0000003600081553.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=622FB8341572F62C00912BB16EA7A5AE2F5406644CCD62347CFF86E802A8C347)

本文将介绍沉浸式原理、实现方案，并提供常见沉浸式页面开发场景下适配问题的解决方案。

* [顶部或底部背景延伸案例](#顶部或底部背景延伸案例)

* [挖孔避让案例](#挖孔避让案例)

* [自由窗口标题栏沉浸案例](#自由窗口标题栏沉浸案例)

## 实现原理

沉浸式实现主要考虑如下两个因素：

1. 实现沉浸式效果：通过特定方法、属性或接口，使页面突破安全区或标题栏限制，延伸至目标区域。

   页面沉浸式效果实现方案分为窗口、组件两个层级：
   * 窗口级：应用级全局沉浸，作用于所有页面。
   * 组件级：作用于当前组件，可针对单个页面内的多个组件分别配置。
2. 避让处理：避免页面内容与避让区的系统信息（如电量、时间）、交互功能（如导航条手势）或窗口控制键（如关闭、最小化）发生遮挡和冲突。

### 实现沉浸式效果

* 方案一：组件设置背景沉浸（组件级）

  组件与避让区边界重合时，设置组件的[background()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#background10)属性，将组件背景扩展至避让区，页面布局仍在安全区内。

  该接口为组件级，不同组件可设置不同背景色并扩展至对应避让区（如顶部组件设置红色背景并扩展至顶部状态栏，底部组件设置蓝色背景并扩展至底部导航条）。若页面背景色统一，可设置最外层父组件的background()属性，实现页面的沉浸式效果。

  此方案中，只需设置一次代码属性，即可实现同一组件在不同窗口模式、窗口方向下的沉浸效果。但界面元素仅做绘制延伸，无法单独布局至状态栏和导航条区域。当页面支持滚动时，滚动区域无法延伸至状态栏和导航条。

  |原始布局（设置backgroundColor()效果）|组件设置背景沉浸|
  |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/KeGEzIKvS625XzOM0tG1Cw/en-us_image_0000003600141500.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D9E440F0A55B7BD8F6B3ADE7BD3899868681F691A7CAE71A37B634DEB37D008)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/2roAa5iVS_mBm88mM5pEMQ/en-us_image_0000003600200042.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=47D1489FFA6E043FA7081E5F0590E41CBBDDD762448F0999EA938E8BC64FA898)|

  > 说明
  >
  > [backgroundColor()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#backgroundcolor)：背景颜色限定在安全区内。
  >
  > [background()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#background10)：背景颜色扩展至顶部状态栏及底部导航条区域。
* 方案二：组件设置页面沉浸（组件级）

  通过[ignoreLayoutSafeArea()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#ignorelayoutsafearea20)将布局策略设置为[LayoutPolicy](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/ts-universal-attributes-size#layoutpolicy15).matchParent以适配父组件，页面背景与布局均扩展至顶部状态栏和底部导航条。作为组件级的沉浸式方案，每个页面均需单独配置。当页面内容与避让区发生冲突时，需由开发者手动进行避让处理。

  |原始布局|组件设置页面沉浸|
  |:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/QAEaFs6eQ62vWLIyjSvxlw/en-us_image_0000003600081554.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E28AF695732BB3229AFC7E6675E4CF98980DA36A303F089661C59ABF8A1E92BA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/KZWCUu7WSG6D2_czd8IWTA/en-us_image_0000003600141501.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDC718179210DC167EEDE94CB11797D3B873DD01915CA0B70B84A953DFAD0639)|

* 方案三：安全区域扩展（组件级）

  设置组件的[expandSafeArea](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#expandsafearea)属性，将组件的安全区域延伸至状态栏或导航条区域，同时保持子组件在安全区内布局，无需额外避让处理。支持指定系统避让区域类型（[SafeAreaType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#safeareatype)）和延伸方向（[SafeAreaEdge](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#safeareaedge)），实现沉浸式的方案可参考[组件安全区方案](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-develop-apply-immersive-effects#组件安全区方案)。

  |原始布局|扩展至状态栏和导航条|仅扩展至状态栏|仅扩展至导航条|
  |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/W3pBsuejRNaT95sJfYA5wA/en-us_image_0000003600200043.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=13EF6C427992D11B0562265E34462B1051F667D57721C0A7E0714B848172ACE9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/dNhleNpYTh-_fJMftmunsg/en-us_image_0000003600081555.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=08FA87540C07B18CA73DB312CF593884D3AD4B074E2333116B37CF77262CC5D1)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/_ISYFL21TNqUW_2vNFeSRw/en-us_image_0000003600141502.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EDDEA2006B96FA0FEB74F60AAA3887AFD53D2AAE1CA64C865340DE3ED366EA9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ED-uILEMRH2TdsNCSU0UQg/en-us_image_0000003600200044.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=D036C1FFCC5E3B971E166CA1209FC3CDC48EE01CCA73FB8E3579B652F1724829)|

  > 说明
  > * 边界重合要求：组件必须与安全区域边界重合（例如顶部组件需紧贴屏幕顶部）。
  >
  > * 组件尺寸限制：配置expandSafeArea属性将组件进行绘制扩展时，需要关注组件不能配置固定宽高尺寸，百分比除外。
  >
  > * 滚动容器限制：当父容器是滚动容器时，expandSafeArea属性设置无效。

* 方案四：窗口设置沉浸式显示（窗口级）

  调用窗口强制全屏布局接口[setWindowLayoutFullScreen()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9)设置窗口为沉浸式布局。页面布局范围从安全区域扩展为整个窗口（包括状态栏和导航条），布局范围扩展效果同组件设置页面沉浸。

  该方案为窗口级沉浸方案，沉浸式布局生效时，所有页面均开启全屏模式，需要开发者在各页面进行避让处理。

各沉浸式方案对比如下：

|对比维度|组件设置背景沉浸|组件设置页面沉浸|安全区域拓展|窗口设置沉浸式显示|
|:---|:-------------------------------------|:-----------------------------|:-------------------------------------|:------------------|
|级别|组件级|组件级|组件级|窗口级|
|特点|仅背景扩展至避让区，内容默认在安全区|背景与内容均扩展至避让区|仅背景扩展至避让区，内容默认在安全区 支持指定系统避让区域类型和延伸方向|所有页面布局范围扩展至全屏，不自动避让|
|使用场景|仅页面背景沉浸的场景|需组件内容完全覆盖屏幕的场景|需要指定延伸区域类型的局部延伸场景|应用所有页面均需实现沉浸式|
|优点|使用简单，易理解 一次配置适配不同窗口模式、窗口方向 支持多组件不同背景扩展|使用简单，易理解 一次配置适配不同窗口模式、窗口方向|能够对扩展不同的安全区域进行配置 子组件仍在安全区内布局，无需额外的避让处理|全局统一生效，适配逻辑集中|
|缺点|滚动内容无法延伸至避让区 需为每个页面单独配置|内容易与避让区元素冲突，需手动处理避让 需为每个页面单独配置|滚动内容无法延伸至避让区 参数复杂，理解成本过高|需手动计算避让区高度，处理所有内容避让|

窗口沉浸式效果由不同页面的沉浸实现，页面沉浸式效果由不同组件的沉浸策略组合而成。建议通过组件沉浸方案为每个页面配置不同的沉浸策略，以实现应用的沉浸效果。

### 避让处理

由于避让区本身有内容展示（如状态栏中的电量、时间等系统信息），或是手势交互（如导航条点击或上滑），在实现应用页面沉浸式效果后，往往会和避让区域产生UI元素的遮挡、视觉上的违和或交互上的冲突等问题，开发者可以针对不同场景选择合适的方式进行适配。

* 使用Window.[setWindowSystemBarEnable()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowsystembarenable9)方法或Window.[setSpecificSystemBarEnabled()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setspecificsystembarenabled11)方法设置状态栏和导航条的显隐。

|显示状态栏和导航条|隐藏状态栏和导航条|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/SX3xolLbT4igyzaepUZ9kg/en-us_image_0000003600081556.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=17AAE8EA6DDE9D4000220A1CBA5BBF3291D0DB562A470115F8112F69F8A59FCD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/lZX25OnPT9CL_ZpdoQX8wg/en-us_image_0000003600141503.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E2E2DB27F800D668A3473DD857AAE9CA2260624981063DA965E5FC21252D392)|

* 使用Window.[getWindowAvoidArea()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#getwindowavoidarea9)方法获取避让区域的高度，设置应用页面内容的上下padding实现避让状态栏和导航条。

|避让前|避让后|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/ZMgdDubaRQiNAhNpW0Xv4Q/en-us_image_0000003600200045.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E0465F284F8C41E2C5790BD7B74201F96BD6B1DB8AD920C95D9D736A5305D26)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/I-_ceMrNREqzXMA_fwSVxw/en-us_image_0000003600081557.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=57E45DCC2E3630CE85789EFFF71826E9E7AC2F877D244536D103DE154300F69E)|

* 使用[on('avoidAreaChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onavoidareachange9)动态监听避让区变化。
  * 通过[AvoidAreaType](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-window-e#avoidareatype7).TYPE_SYSTEM获取状态栏区域信息。
  * 通过AvoidAreaType.TYPE_NAVIGATION_INDICATOR获取底部导航条区域信息。
  * 通过AvoidAreaType.TYPE_CUTOUT获取挖孔区信息。

### 自由窗口标题栏沉浸

在电脑设备及平板和Mate XTs设备的自由多窗模式下，开发者可以设置应用窗口的标题栏不可见，将应用页面扩展至原标题栏区域，实现窗口的沉浸式效果。组件沉浸式的策略不适用于自由窗口标题栏的沉浸，需要开发者单独适配。

自由窗口标题栏包含应用图标、应用名称和三个按钮（全屏/还原、最小化、关闭）。通过设置标题栏不可见，隐藏应用图标和应用名称，保留三键区，实现窗口的沉浸式效果。

* 使用[setWindowDecorVisible](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)(false)设置隐藏标题栏，只显示右上角三键，此时应用页面拓展至标题栏区域。

* 使用[setWindowDecorHeight()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorheight11)接口设置标题栏高度，控制右上角三键区显示以及显示高度。

* 使用[setDecorButtonStyle()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setdecorbuttonstyle14)接口设置右上角按钮颜色、大小、间距、圆角半径等样式。

* 使用[getTitleButtonRect()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#gettitlebuttonrect11)获取窗口标题栏上的三键区位置和大小，用于不同场景下的页面布局避让。

* 使用[on('windowTitleButtonRectChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onwindowtitlebuttonrectchange11)注册右上角三键大小变化监听。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Lf7oArQFQEyvZdrZGMX0yQ/en-us_image_0000003600141504.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A59945D81C179B2C20E1C1CB317897F4460E117BA171C91CCDFAC072A430137)

## 顶部或底部背景延伸案例

### 场景描述

页面背景需延伸至状态栏与导航条区域，页面内容在安全区内展示。

|全屏|分屏|悬浮窗|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/1Q8ruvAVTaGvYVgqKYBGEA/en-us_image_0000003600200046.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=59798D9A39FECB19771107A34421175A2C528F4BADC135A0CE80599F0806ABBE)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/ytShOAB9RaaElcVqakUsNw/en-us_image_0000003600081558.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C3E74816504EEEB2EC2D84AF28CC59B3668949B1BA69B262047DED124132E52)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/sV2DpN_2TJWYN-KyxO-RRg/en-us_image_0000003600141505.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF870E3B7A59F9A252CF0C897A9E8D5A1A9F8AE069DE5821D658810122AE8C0E)|

### 开发步骤

1. 方案一：组件设置背景沉浸

   组件设置[background()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#background10)实现背景延伸，内容自动保留在安全区内，自动适配不同窗口模式和窗口方向下避让区的变化。

   ```TypeScript
   Column() {
     // ...
   }
   // Add a background for the component to achieve immersive background effect
   .background('#F1F3F5')
   ```

2. 方案二：组件设置页面沉浸 + 避让处理

   * 通过设置[ignoreLayoutSafeArea()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#ignorelayoutsafearea20)并设置高度为LayoutPolicy.matchParent适应父组件，将页面扩展至避让区。

     ```TypeScript
     Column() {
      // ...
     }
     // Expands the layout safe area of a component.
     .ignoreLayoutSafeArea()
     .height(LayoutPolicy.matchParent)
     ```

   * 通过Window.[getWindowAvoidArea()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#getwindowavoidarea9)方法获取状态栏和导航条高度，并用状态变量avoidSystem记录。

     ```TypeScript
     // Get the avoid area.
     this.mainWindowInfo.avoidSystem = this.mainWindow.getWindowAvoidArea(window.AvoidAreaType.TYPE_SYSTEM);
     ```

   * 使用[on('avoidAreaChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onavoidareachange9)事件监听避让区域的变化，在监听回调中更新状态变量avoidSystem。

     ```TypeScript
     public onAvoidAreaChange: (avoidOptions: window.AvoidAreaOptions) => void =
       (avoidOptions: window.AvoidAreaOptions) => {
         if (avoidOptions.type === window.AvoidAreaType.TYPE_SYSTEM) {
           // Default area of the system.
           this.mainWindowInfo.avoidSystem = avoidOptions.area;
         } else if (avoidOptions.type === window.AvoidAreaType.TYPE_CUTOUT) {
           // Cutout area.
           this.mainWindowInfo.avoidCutout = avoidOptions.area;
           this.updateAvoidPadding(avoidOptions.area);
         } else if (avoidOptions.type === window.AvoidAreaType.TYPE_SYSTEM_GESTURE) {
           // Side return gesture area.
           this.mainWindowInfo.avoidSystemGesture = avoidOptions.area;
         } else if (avoidOptions.type === window.AvoidAreaType.TYPE_KEYBOARD) {
           // Fixed soft keyboard area.
           this.mainWindowInfo.avoidKeyboard = avoidOptions.area;
         } else if (avoidOptions.type === window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR) {
           // Bottom navigation bar.
           this.mainWindowInfo.avoidNavigationIndicator = avoidOptions.area;
         }
       };
     ```

   * 设置组件的上下padding分别为状态栏和导航条的高度，使内容避让状态栏和导航条，仅在安全区域显示。

     ```TypeScript
     Column() {
       // ...
     }
     // ...
     // Set the top and bottom padding to avoid status bar and navigation bar.
     .padding({
       top: this.windowUtil?.mainWindowInfo.avoidSystem?.topRect.height + 'px',
       bottom: this.windowUtil?.mainWindowInfo.avoidNavigationIndicator?.bottomRect.height + 'px'
     })
     ```

   推荐使用上述两种方案实现，相比窗口设置沉浸显示和安全区域拓展，这两种方案实现方式简单易理解，且自动适配不同窗口模式和方向。

## 挖孔避让案例

### 场景描述

在需要充分利用屏幕可视区域的场景中，若要在状态栏显示重要信息或操作按钮，不仅需隐藏原始状态栏和导航条，还需对挖孔区域进行避让。这种情况下可以将背景全屏沉浸，内容区对挖孔区域做避让处理。

在以下场景中，挖孔区尺寸可能发生变化，因此需要监听避让区高度等信息的变化，确保UI布局及时适配调整。

* 窗口模式切换（全屏/悬浮窗/分屏等）

* 设备旋转

* 折叠状态切换（展开、折叠）

以设备旋转为例，效果图如下。

|竖屏-挖孔区在顶部|横屏-挖孔区在左侧|反向竖屏-挖孔区在底部|反向横屏-挖孔区在右侧|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/nPH2uqBvRCWjvmmg55a2Fg/en-us_image_0000003600200047.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=860C15436D0D539D2AD5921951A1AEB63EB01F06A682370158D6812CD037BBBD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/woKl4lKbRmyVdreqFqdoxA/en-us_image_0000003600081559.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=27BD1D1BA13749CCAABAFE94E938A9D52FA19E8F128D6B499D4B702088154A0B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/KfV_Jd7pQFGWU1RJZxFjjA/en-us_image_0000003600141506.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA67F294D6CACD2545320084407110378F87E53A72524FDB707E33B1EDD88E21)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/6BUiYj5PTI2D0VgrL3tfBQ/en-us_image_0000003600200048.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7589AE60029D0F40921321FF0194E71AE7E218F1E79C78DCC688E6CEBF68658B)|

### 开发步骤

1. 使用[ignoreLayoutSafeArea()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#ignorelayoutsafearea20)和height(LayoutPolicy.matchParent)，实现页面沉浸。

   ```TypeScript
   Column() {
     // ...
   }
   // Expands the layout safe area of a component.
   .ignoreLayoutSafeArea()
   .height(LayoutPolicy.matchParent)
   ```

2. 使用[setWindowSystemBarEnable()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowsystembarenable9)隐藏状态栏和导航条。

   ```TypeScript
   // Hide the status bar and navigation bar.
   this.mainWindow.setWindowSystemBarEnable([]).catch((error: BusinessError) => {
     let err = error as BusinessError;
     hilog.error(0x0000, 'testLog', `setWindowSystemBarEnable failed. Code:${err.code}, message:${err.message}`);
   });
   ```

3. 使用[on('avoidAreaChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onavoidareachange9)动态监听避让区变化，通过AvoidAreaType.TYPE_CUTOUT来获取挖孔区域信息。

   ```TypeScript
   public onAvoidAreaChange: (avoidOptions: window.AvoidAreaOptions) => void =
     (avoidOptions: window.AvoidAreaOptions) => {
       if (avoidOptions.type === window.AvoidAreaType.TYPE_SYSTEM) {
         // Default area of the system.
         this.mainWindowInfo.avoidSystem = avoidOptions.area;
       } else if (avoidOptions.type === window.AvoidAreaType.TYPE_CUTOUT) {
         // Cutout area.
         this.mainWindowInfo.avoidCutout = avoidOptions.area;
         this.updateAvoidPadding(avoidOptions.area);
       } else if (avoidOptions.type === window.AvoidAreaType.TYPE_SYSTEM_GESTURE) {
         // Side return gesture area.
         this.mainWindowInfo.avoidSystemGesture = avoidOptions.area;
       } else if (avoidOptions.type === window.AvoidAreaType.TYPE_KEYBOARD) {
         // Fixed soft keyboard area.
         this.mainWindowInfo.avoidKeyboard = avoidOptions.area;
       } else if (avoidOptions.type === window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR) {
         // Bottom navigation bar.
         this.mainWindowInfo.avoidNavigationIndicator = avoidOptions.area;
       }
     };
   ```

4. 根据挖孔区方位，确定避让方向，并记录在状态变量avoidAreaPadding中。

   * 挖孔区在顶部，则顶部避让 = 挖孔区距屏幕顶部边缘的距离 + 挖孔区域的高度。
   * 挖孔区在左侧，则左侧避让 = 挖孔区距屏幕左侧边缘的距离 + 挖孔区域的宽度。
   * 挖孔区在右侧，则右侧避让 = 屏幕宽度 - 挖孔区距屏幕左侧边缘的距离。
   * 挖孔区在底部，则底部避让 = 屏幕高度 - 挖孔区距屏幕顶部距离。

   ```TypeScript
   updateAvoidPadding(area: window.AvoidArea) {
     const avoidAreaPadding: Padding = {};
     try {
       // Top cutout area: set top padding.
       if (area.topRect.height > 0) {
         avoidAreaPadding.top = this.uiContext?.px2vp(area.topRect.height + area.topRect.top);
       }
       // Left cutout area: set left padding.
       if (area.leftRect.width > 0) {
         avoidAreaPadding.left = this.uiContext?.px2vp(area.leftRect.left + area.leftRect.width);
       }
       // Right cutout area: set right padding.
       if (area.rightRect.width > 0) {
         avoidAreaPadding.right = this.uiContext?.px2vp(display.getDefaultDisplaySync().width - area.rightRect.left);
       }
       // Bottom cutout area: set bottom padding.
       if (area.bottomRect.height > 0) {
         avoidAreaPadding.bottom = this.uiContext?.px2vp(display.getDefaultDisplaySync().height - area.bottomRect.top);
       }
     } catch (error) {
       let err = error as BusinessError;
       hilog.error(0x0000, 'TestLog', `Failed to set avoid padding. Code: ${err.code}, message: ${err.message}`);
     }
     this.mainWindowInfo.avoidAreaPadding = avoidAreaPadding;
   }
   ```

5. 设置组件padding，进行避让。

   ```TypeScript
   Column() {
     // ...
   }
   // ...
   // Set paddings to avoid notch.
   .padding(this.mainWindowInfo?.avoidAreaPadding)
   ```

## 自由窗口标题栏沉浸案例

### 场景描述

自由窗口模式下，需隐藏默认标题栏，保留关闭、最小化、最大化三键区，使页面延伸至原标题栏区域，实现窗口沉浸式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/JNsQLFEKT1SnXeNu3vjqow/en-us_image_0000003600081560.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B26255E1A3AEB27473E20D4C69ED0E0A5C3FB17496D680B8EE2933E3332345F)

### 开发步骤

1. 使用[setWindowDecorVisible](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorvisible11)(false)接口设置标题栏的隐藏，仅保留右上角的三键区。

   ```TypeScript
   this.mainWindow.setWindowDecorVisible(false);
   ```

2. 使用[setWindowDecorHeight()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setwindowdecorheight11)接口设置标题栏高度，控制右上角三键区显示高度。

   ```TypeScript
    this.mainWindow.setWindowDecorHeight(56);
   ```

3. 使用[setDecorButtonStyle()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setdecorbuttonstyle14)接口设置右上角按钮大小，和页面顶部icon大小保持一致。

   ```TypeScript
   this.mainWindow.setDecorButtonStyle({ buttonIconSize: 24 });
   ```

4. 使用[on('windowTitleButtonRectChange')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#onwindowtitlebuttonrectchange11)注册右上角三键大小变化监听，用于页面布局避让。

   ```TypeScript
   public onWindowButtonRectChange: (titleButtonRect: window.TitleButtonRect) => void =
     (titleButtonRect: window.TitleButtonRect) => {
       // Update the rectangle information of the title bar button.
       this.mainWindowInfo.titleButtonRect = titleButtonRect;
     }
   ```

5. 使用padding进行布局避让。

   ```TypeScript
   Column() {
     // ...
   }
   .padding({
     right: this.mainWindowInfo.isImmersive === ImmersiveType.IMMERSIVE ? this.mainWindowInfo.titleButtonRect?.width :
       0
   })
   ```

## 示例代码

[实现沉浸式页面效果](https://gitcode.com/harmonyos_samples/Immersive)

