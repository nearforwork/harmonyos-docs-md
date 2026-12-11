# 股票行情折叠屏适配解决方案

## 概述

折叠屏、平板等宽屏设备展开后，屏幕宽度远大于手机竖屏，股票行情应用若仍按单栏布局呈现，会出现K线可读区域过大、详情信息远离视线、多只股票对比需要来回切换的问题。本方案围绕三类高频场景，提供随窗口宽度自适应的行情浏览能力：

* **宽窄窗自适应选股与行情浏览**：自选股列表以侧边栏承载，宽窗推挤让位（Embed），窄窗浮层叠加（Overlay），收起后K线铺满内容区。
* **宽屏双股对比**：基于平行视界购物模式，在右栏个股页的详情栏内发起横向对比，两栏分别渲染两只股票的完整个股页；点击侧边栏按"左点右出"切换右栏股票，逐层返回至铺满浏览态。
* **AI分析窗口并行**：AI分析以独立UIAbility（multiton多实例）拉起，通过StartOptions进入系统分屏右半屏，与主窗并行查看且互不挤压。

示例中的股票数据与AI应答均为本地模拟，仅用于演示交互，不涉及真实行情接口、账号体系或交易链路。侧边栏可替换为持仓、条件单列表，对比页可替换为基金、债券等可对比标的，独立窗口也可承载资讯、下单确认等需要与主窗并行查看的内容。

## 宽窄窗自适应选股与行情浏览

### 场景描述

直板机竖屏下侧边栏默认收起，自选股列表从左滑出为浮层，选中股票后K线与详情占满屏幕；折叠屏展开或平板横屏时侧边栏常驻左侧推挤让位，K线、成交量与近120日涨跌分布按剩余宽度重新排版；系统分屏把主窗压到半屏时自动退回浮层，K线不因侧边栏展开被压缩。宽屏下指针移到K线上时，十字游标线跟随并高亮对应交易日。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/-aBIfvzlSaaSFQRkn466KA/zh-cn_image_0000002834354367.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9995A8935EC17B7A136B1004AAB7C7E8C4852BD522CAA03B67ECC37A89AB7B2 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/awCbmgSGTGqu2N7Onwg5WQ/zh-cn_image_0000002834354369.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF27DD8DD815B0EE85E34936C03310A910FFB8013FEC9EA95EC587B850A901D1 "单击放大")

### 实现原理

侧边栏由SideBarContainer承载，根容器通过onAreaChange实时跟踪窗口宽度，以700vp为界在Embed与Overlay之间切换类型；显隐状态统一收敛到应用级状态，顶栏开关、内容区点击与左滑手势都改写同一个状态。K线由Canvas按当前画布宽高全量计算布局，可见蜡烛数、价格区间、成交量与日期轴分区全部由宽度推导，栏宽变化时只重绘不重建组件。

游标按横坐标反算可见蜡烛索引，绘制十字线与高亮蜡烛，指针离开画布即清除；索引回调给详情与AI解读复用。

### 开发步骤

1. 侧边栏容器根据窗口宽度切换类型，浮层模式需要不透明底色，避免K线从侧边栏下方透出。

   ```ts
   SideBarContainer(this.overlaySidebar ? SideBarContainerType.Overlay : SideBarContainerType.Embed) {
     // Sidebar: watchlist panel
     Column() {
       StockListPanel({
         onPickStock: (id: string): void => {
           this.tapOpenStock(id);
         },
         onCompare: (id: string): void => {
           this.compareFromNav(id);
         },
         onAskAi: (id: string): void => {
           this.askFromPalette(id);
         }
       })
     }
     .width('100%')
     .height('100%')
     // Overlay float needs opaque background to stay readable above the chart
     .backgroundColor(Theme.BG_PAGE)
   ```

2. 关闭内置控制按钮与autoHide，侧边栏显隐完全由应用状态驱动，避免内置交互与业务状态不同步。

   ```ts
   .sideBarWidth(Breakpoint.SIDEBAR_WIDTH)
   .showSideBar(appStore.sidebarShow)
   .minContentWidth(320)
   // No built-in divider drag (autoHide off): Embed opens/closes only via the top-bar toggle;
   // the overlay drawer also dismisses via tap-outside (content onClick) and swipe-left (panel pan)
   .autoHide(false)
   // Hide built-in control button, sidebar toggles only from top bar
   .showControlButton(false)
   ```

3. 根容器跟踪窗口宽度，作为Overlay与Embed的判定依据。

   ```ts
   .onAreaChange((_oldArea: Area, newArea: Area) => {
     this.winW = newArea.width as number;
   })
   ```

4. K线按画布宽高推导可见区域，栏宽变化后直接按新尺寸重绘。

   ```ts
   const visibleCount: number = Math.min(Math.max(Math.floor((w - LEFT_PAD - RIGHT_PAD) / 10), 30), all.length);
   const startIdx: number = all.length - visibleCount;
   const plotW: number = w - LEFT_PAD - RIGHT_PAD;
   const step: number = plotW / visibleCount;
   const bodyW: number = Math.max(step * 0.6, 1.5);
   const candleH: number = h * CANDLE_AREA_RATIO;
   const volTop: number = h * (CANDLE_AREA_RATIO + 0.02);
   const volH: number = h * VOLUME_AREA_RATIO;
   const dateTop: number = h - h * DATE_AREA_RATIO;
   ```

## 宽屏双股对比

### 场景描述

三折叠完全展开后，左栏为浏览股、右栏为对比股，两栏各自渲染K线、指标与详情，双击任一栏可收起该栏详情让K线占满整栏。点击侧边栏按"左点右出"切换右栏股票，右栏发起对比后原股票留在左栏，逐层返回至栈空时回到铺满的浏览态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/9kjRV4q8TZKaKo1vHR6fYQ/zh-cn_image_0000002806114966.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=D164DCB5834FA498B2FC46157280BD5640177BAE04D3025A7B9783EC7DDADE43 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/nUNF4CQIRDOabvcyvTK2dw/zh-cn_image_0000002805955048.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=E39F51DAD63120717FBB859E1229051E98D1F120DEDAADB68E4BCE39E67EAE9C "单击放大")

### 实现原理

平行视界由easyGo配置的navigationSplit购物模式（mode: 0）提供：栈顶页面渲染在右栏，次栈顶渲染在左栏，右栏内容变化推动左栏让位。Navigation不常驻，由对比状态决定是否挂载，避免空栈时也分出一个占位右栏。

左右栏显示哪只股票不引入额外业务状态，按栈深度推导：栈空为铺满浏览态，深度1为对比初始态（左栏镜像浏览股），深度2及以上取栈顶两只股票。

### 开发步骤

1. 在easyGo配置文件中声明宽窗与方窗都使用购物模式，并允许在系统分屏下继续生效。

   ```json
   {
     "common": {
       "displayModeOptions": {
         "wideWindowMode": "navigationSplit",
         "squareWindowMode": "navigationSplit",
         "navigationSplitOptions": {
           "homePage": "navBar",
           "mode": 0,
           "wideSplit": { "isDraggable": true },
           "squareSplit": { "isDraggable": true },
           "enableInSplitScreen": true,
           "disablePlaceholder": true,
           "splitDividerColor": {
             "light": "#14000000",
             "dark": "#14000000"
           }
         }
       }
     }
   }
   ```

2. 按对比状态条件挂载Navigation：无对比股票时个股页直接铺满内容区，进入对比后才挂载并分栏。

   ```ts
   Stack() {
     // Browse mode: no Navigation mounted, stock page fills the content area
     if (appStore.compareStockId === '') {
       StockContentView({
         stockId: appStore.navStockId,
         showBack: false,
         onCompare: (id: string): void => {
           this.compareFromNav(id);
         },
         onAnalyzeDay: analyzeDay
       })
     }
     // Compare mode: Navigation mounted, parallel view splits into two columns
     if (appStore.compareStockId !== '') {
       Navigation(this.pathStack) {
         // navBar: browse stock mirrors as left column, compare entry stays in right column
         // backPlaceholder aligns with the right column's back row to avoid title misalignment between the two
         // columns
         StockContentView({
           stockId: appStore.navStockId,
           showBack: false,
           showCompare: false,
           backPlaceholder: true,
           onAnalyzeDay: analyzeDay
         })
       }
       .hideTitleBar(true)
       .navDestination(pageMap)
       // Layout mode is centralized in compareNavMode (AI-docked narrow window goes Stack single column);
       // the navBar keeps half of the content column so both compare columns stay equal width
       .mode(this.compareNavMode)
       .navBarWidth(this.compareNavWidth)
       .navBarWidthRange([120, this.compareNavWidth])
       .layoutWeight(1)
       .backgroundColor(Theme.BG_PAGE)
     }
   }
   .layoutWeight(1)
   // Narrow-window overlay mode: drag-collapse is fully disabled (autoHide off), so the content area takes over
   // tap-collapse explicitly --- tapping the K-line/detail area collapses the overlay (the top bar sits outside
   // the Stack, no bubbling, unaffected)
   .onClick(() => {
     if (this.overlaySidebar && appStore.sidebarShow) {
       appStore.sidebarShow = false;
     }
   })
   // Swipe left on the content area also dismisses the drawer, so the gesture works wherever the finger lands
   .gesture(PanGesture({ fingers: 1, direction: PanDirection.Horizontal, distance: 1 })
     .onActionEnd((event: GestureEvent): void => {
       if (this.overlaySidebar && appStore.sidebarShow && event.offsetX < -40) {
         appStore.sidebarShow = false;
       }
     }))
   ```

3. 栈操作与系统返回手势后统一按栈深度推导左右栏股票，浏览态只切浏览股不产生路由跳转。

   ```ts
   public syncViewFromStack(stack: NavPathStack): void {
     const names: string[] = stack.getAllPathName();
     const ids: string[] = [];
     // Collect at most two stock ids from stack top
     for (let i: number = names.length - 1; i >= 0 && ids.length < 2; i--) {
       if (names[i].startsWith('stock_')) {
         const p: string = stack.getParamByIndex(i) as string;
         if (typeof p === 'string' && p !== '') {
           ids.push(p);
         }
       }
     }
     const right: string = ids.length > 0 ? ids[0] : '';
     const left: string = ids.length > 1 ? ids[1] : '';
     if (right === '') {
       // Stack empty: browse mode, page fills the area
       this.compareStockId = '';
       this.mainStockId = this.navStockId;
     } else if (left === '') {
       // Depth 1: compare initial state, browse stock mirrors as left column
       this.compareStockId = right;
       this.mainStockId = this.navStockId;
     } else {
       // Depth >= 2: push state, second top is left column
       this.compareStockId = right;
       this.mainStockId = left;
     }
   }
   ```

## AI分析窗口并行

### 场景描述

在个股页点击顶栏"唤起AI"，分析窗口以系统分屏右半屏拉起，主窗保持在左侧继续看盘，AI窗口读取当前股票上下文完成问答；重复唤起时先关闭存量实例再创建新实例，不叠加多个分析窗口。设备不支持分屏参数时，窗口退化为贴右的窄条浮动窗。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/68L9YZvaQRKxTevmoK9vGw/zh-cn_image_0000002805954834.png?HW-CC-KV=V1&HW-CC-Date=20261211T013500Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E6370131606A3C8113CAA9D51E7C9D896C848D5BA2CB93B8830CDE72C0E9959 "单击放大")

### 实现原理

AI窗口由独立UIAbility承载，launchType配置为multiton保证每次拉起都是新实例；拉起前先广播强制关闭事件清理存量窗口，再用StartOptions声明分屏模式与等分比例。分屏参数不被支持时回退为普通拉起，由窗口几何计算把窗口压成贴右窄条。主窗与AI窗各自设置全屏布局并各自读取避让高度，避让值按窗口隔离。

### 开发步骤

1. 拉起AI窗口前先广播关闭存量实例，再用StartOptions声明分屏模式与等分比例，失败时回退为普通拉起。

   ```ts
   /** Launch a standalone AI instance (multiton), preferably presented as the right half of a split screen. */
   public static async startAiPanel(): Promise<boolean> {
     const now: number = Date.now();
     if (now - AiAbilityLauncher.lastStartMs < THROTTLE_MS) {
       return false;
     }
     AiAbilityLauncher.lastStartMs = now;
     const ctx: common.UIAbilityContext | undefined = AppStorage.get<common.UIAbilityContext>('mainUiContext');
     if (ctx === undefined) {
       hilog.error(DOMAIN, TAG, 'mainUiContext not found');
       return false;
     }
     // Snapshot the main window before the split pair forms: once split, the system may resize or dock the main window
     // and not put it back when the AI window closes
     const mainWin: window.Window | undefined = AppStorage.get<window.Window>('mainWindowRef');
     if (mainWin !== undefined) {
       try {
         const status: window.WindowStatusType = mainWin.getWindowStatus();
         if (status !== window.WindowStatusType.SPLIT_SCREEN && status !== window.WindowStatusType.MINIMIZE) {
           AppStorage.setOrCreate<window.Rect>('mainRectBeforeSplit', mainWin.getWindowProperties().windowRect);
           AppStorage.setOrCreate<window.WindowStatusType>('mainStatusBeforeSplit', status);
         }
       } catch (e) {
         hilog.warn(DOMAIN, TAG, 'snapshot main window failed: %{public}s', JSON.stringify(e));
       }
     }
     // Close existing AI instance first, multiton never reuses
     emitAppEvent(AppEventId.AI_FORCE_CLOSE, { reason: 'relaunch' });
     const want: Want = {
       bundleName: 'com.example.foldablestocktickerdisplay',
       abilityName: 'AiAbility',
       parameters: { 'windowStyle': 'split' }
     };
     // Specify the split ratio on launch: the new instance enters system split screen, 1:1 with the main window.
     // Half-width AI window leaves no room for the sidebar, collapse it in advance
     // (shared appStore state); keep the sidebar if a narrower window (e.g. THIRD ratio) is provided later.
     const splitOptions: StartOptions = {
       windowMode: AbilityConstant.WindowMode.WINDOW_MODE_SPLIT_SECONDARY,
       splitRatio: window.SplitRatioPreference.EQUAL
     };
     appStore.sidebarShow = false;
     try {
       await ctx.startAbility(want, splitOptions);
       return true;
     } catch (e) {
       hilog.warn(DOMAIN, TAG, 'split start failed, fallback: %{public}s', JSON.stringify(e));
     }
     // Split params unsupported, fall back to plain launch
     const plainWant: Want = { bundleName: want.bundleName, abilityName: want.abilityName };
     try {
       await ctx.startAbility(plainWant);
       return true;
     } catch (e) {
       hilog.error(DOMAIN, TAG, 'startAiPanel failed: %{public}s', JSON.stringify(e));
       return false;
     }
   }
   ```

2. 主窗与AI窗各自设置全屏布局，按避让高度留白，避让值按窗口隔离避免分屏时互相覆盖。

   ```ts
   /**
    * Immersive layout: the window draws full screen (background extends under the status bar and navigation bar),
    * with content inset by the UI layer according to the avoid heights. Avoid heights (vp) are written to appStore
    * and updated dynamically via avoidAreaChange (split screen / foldable state changes).
    */
   private async setupImmersive(): Promise<void> {
     try {
       const w: window.Window = await window.getLastWindow(this.context);
       this.mainWindow = w;
       // Shared with AiAbilityLauncher so it can snapshot the main window before a split pair forms
       AppStorage.setOrCreate<window.Window>('mainWindowRef', w);
       w.setWindowLayoutFullScreen(true);
       w.setWindowSystemBarProperties({ statusBarContentColor: '#182431' });
       this.refreshAvoidArea(w);
       this.avoidAreaCb = (): void => {
         this.refreshAvoidArea(w);
       };
       w.on('avoidAreaChange', this.avoidAreaCb);
     } catch (err) {
       // ...
     }
   }

   private refreshAvoidArea(w: window.Window): void {
     try {
       const density: number = display.getDefaultDisplaySync().densityPixels;
       const sys: window.AvoidArea = w.getWindowAvoidArea(window.AvoidAreaType.TYPE_SYSTEM);
       const nav: window.AvoidArea = w.getWindowAvoidArea(window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR);
       appStore.topAvoidVp = Math.ceil(sys.topRect.height / density);
       appStore.bottomAvoidVp = Math.ceil(nav.bottomRect.height / density);
     } catch (err) {
       // ...
     }
   }
   ```

## 环境准备

* 本方案基于DevEco Studio 26.0.0 Release版本进行编译运行。
* 本方案基于API Version 26 Release版本进行开发与验证。
* 支持设备类型：直板机/平板/折叠屏/PC。

## 示例代码

[股票行情折叠屏适配解决方案示例代码](https://gitcode.com/scenario_samples/FoldableStockTickerDisplay)

