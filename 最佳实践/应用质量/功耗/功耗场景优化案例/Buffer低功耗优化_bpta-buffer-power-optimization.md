# Buffer低功耗优化

## 概述

在HarmonyOS中，Buffer是承载自绘制内容循环渲染的主要载体，有别于Vsync统一执行的思想，自绘制内容的生产不依赖于系统事件，而是由三方主导控制。Buffer在渲染过程中通过BufferQueue来进行轮转，采用了生产者与消费者的设计思想，应用将作为生产者将生产好的渲染内容准备好后，从BufferQueue中获取并Flush Buffer，而RS则作为消费者可以通过AcquireBuffer()接口获取Buffer，让该Buffer作为自绘制Surface中的一帧在屏幕上显示，并将使用后的Buffer调用ReleaseBuffer释放进入轮转池。相关的流转逻辑可以参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/2PAkQIJtR9Gr9VsXyiDhtQ/en-us_image_0000003600201697.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=40CE042C69F2D743CD76CD05E6209662F8D97018D2806C1FB1406B234631D856)

开发者可以通过Profiler的Trace工具分析Buffer的流转过程，可按照下图所示的顺序将相关进程置顶排列。其中OS_IPC中包含了render_service的跨进程通信信息，开发者可参考下图虚线所示，根据binder找到对应的生产者进程，详细的Trace点含义如下：

1. "H:RequestBuffer name: xxx queueId: 6631429506443 queueSize: 5 reserveSlotNum: 0"：位于OS_IPC线程泳道，表明Producer申请使用了一帧Buffer，通过binder与生产者的对应进程连接，由生产者执行后续业务。

2. "H:FlushBuffer name: xxx queueId: 6631429506443 sequence: 97784886"：位于OS_IPC线程泳道，表明名称为xxx的Surface的Buffer在此时完成内容生产，已通过BufferQueue交给了消费者侧。其中queueId是Buffer序列的独立id，sequence是每个Buffer的独立id。与此同时，OS_IPC中还可以搜到H:rs_RequestNextVSync，表明下一帧Vsync中，rs会被拉起执行后续业务。

3. "H:AcquireBuffer with PresentTimestamp name: xxx queueId: 6631429506443"：位于render_service线程泳道，表明名为xxx的Surface此时在rs收集该帧的绘制诉求时，rs作为消费者请求了这个Buffer，用于后续的帧绘制。如果成功获取到了该Buffer，会在子Trace中额外打印"H:acquire buffer sequence: 97784886"。

4. "H:ReleaseBuffer name: xxx queueId: 6631429506443 seq: 97784892"：位于RSHardware或RSUniRenderThread线程泳道，该信息通常出现在RSHardwareThread一帧中的最末尾，表明消费者已成功使用该Buffer，并释放该Buffer块，交还给BufferQueue。反之，如果ReleaseBuffer在RSUniRender中出现，则表明此时Buffer无需渲染在屏幕上，属于Buffer空跑问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/A-J7_DphSIW5-G6YQk8t2Q/en-us_image_0000003600082209.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=1185698CDABCF5B527EA1A85DDE336AF08585322B4775AD8DD2789F3FB5861AB)

## 分析思路

在定位问题时，开发者可以按照以下步骤来确定Buffer使用是否无误：

* 在RSHardwareThread泳道中搜索"H:ReleaseBuffer"：如图所示，在选定的时间段内RosenWeb和DisplayNode均释放了一定次数，开发者可以根据右侧的Occurrence统计其出现次数。由于BufferQueue具有循环复用的机制，同一seq会多次复用，如图中RosenWeb由5个Buffer循环复用而成。DisplayNode是应用进程下发绘制指令并经渲染后得到的统一绘制图层，大部分ArkUI组件的刷新也在DisplayNode中体现。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/D-P9mpszTkKtLxZUP4vQow/en-us_image_0000003600142156.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1C70E865E877FEC09FD8646441AD6F24BA0FF89665FCFCA38B37D3DD936D90A)
* 在RSUniRenderThre中搜索"H:ReleaseBuffer"：RSUniRenderThre中也会出现Buffer释放的流程，如下图所示，有一块RosenWeb的BufferQueue在框选时间内循环了174次，该Buffer并未实际造成显示效果，造成了Buffer空跑问题。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/HV9zMBYESoqgXW11ndD3Fg/en-us_image_0000003600201698.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CD88246B8FB3E2010A96CB1CB90549B57FDED6336EFAB8CE8FDA2968ECCC0D5)
* 在render_service泳道中搜索"seq = [空跑Buffer id]"：发现一个空跑的BufferQueue时，可以从中找到一个Buffer id，例如100151309，并在render_service中进行搜索。搜索结果如下，在"H:RsDebug surfaceHandler(id:xxx)"中，开发者可以确认到该Buffer所对应的RS树node id。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/7CHBOX39TGa8HoTSolLPMA/en-us_image_0000003600082210.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=E166D209B4FB7C72700AC7AA12062688300E20EC62D01571A3CE702521C2A562)

开发者可使用HiSmartPerf工具，在"整机测试-RS树可视化展示"处展开RS树，通过id查找的方式找到此BufferQueue对应的rs节点位置，定位到导致空跑问题的自绘制内容。如下图，开发者在TabIndex为0的home页面抓取Trace发现了Buffer空跑问题，通过RsDebug找到问题node id后通过id搜索，在切换至yellow页面时，发现是此处的web buffer预渲染导致的空跑问题。
> 注意
>
> 能够造成空跑问题的Buffer通常并不会在屏幕上显示，所以往往并不会在当前页面被发现，开发者在使用该工具时可以结合页面逻辑，上下滚动、左右切换，以及根据问题复现的步骤依次回溯路径页面来寻找有问题的RS node。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/GYGpU6krQvmTbexQTCfPEg/en-us_image_0000003600142157.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EE0629417602F3B0C89C76AEB4807052A0B1A2D744BDA06B48BE6C2FA68D01E)

## Web预渲染优化案例

### 问题现象

[预渲染优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-develop-optimization#预渲染优化)是一种广泛使用的性能优化手段，让Web组件在挂载之前完成渲染可以有效减少Web初次加载时的时延表现，但处理不当也同样可能引起Buffer类空跑问题。在Web类应用中，对于预加载的离线Web节点，开发者需要确保这些后台的Web处于冻结状态，不会产生持续性的冗余Buffer影响正常场景的功能。下图展示了一个在非Web首页通过Tab预加载两个Web页面的Trace，分析Buffer的Release情况，发现Trace中RSUniRenderThre的帧率表现高于实际的显示帧率，表明空跑问题存在。进一步观察发现，RSUni中有两处ReleaseBuffer，来自两个不同的queueId，由此可以推断该页面可能存在两个离线的Web组件正在后台渲染，带来冗余负载。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/xylHaJ4-SEiqFwbd7FDCuw/en-us_image_0000003600201699.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D51A019D2264EB60403152B1CB8694A444EA4868543178DEEAF2FF38C60509A)

开发者可以通过HiSmartPerf的RS树工具定位Buffer位置，除此之外，推荐开发者充分利用Web DevTools工具，参考[使用DevTools工具调试前端页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-debugging-with-devtools)，开发者可以通过端口投射的方式展示当前页面中所有的Web页面加载情况。如下图所示，端口投射成功后"1"处填写投射端口，"2"处将显示所有创建成功的web对象，点击其中的两个网页可查看其当前活跃状态，如"3""4"则分别对应了处于冻结状态和活跃状态的页面，点击inspect观察表现情况。这种活跃/冻结状态可以调用WebController.onActive/onInactive来控制，原则上，并非在屏幕显示范围内的Web不应处于活跃状态，避免带来Buffer空跑问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/miXkdpFqS8ywOXT8L231hQ/en-us_image_0000003600082211.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EA7DBE69BBAD3EFD8A8F7A0EB249B4BD34B4C2E1297EB083FD3287D0982A012)

### 优化思路

> 说明
>
> 当前系统对Web组件接入了可见性回调[onVisibleAreaApproximateChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-visible-area-change-event#onvisibleareaapproximatechange17)来方便开发者规避大部分Web空跑问题，该接口可以保证当Web挂载到ArkUI树上之后，跟随Web组件的可见性来控制Controller，当组件不可见时设置Web为冻结，可见时设置为活跃。但可见性接口对于离线组件不会返回结果，依赖三方开发者进行控制。

开发者可通过[Class(WebviewController)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-webview-webviewcontroller)的onActive()方法和onInactive()方法来控制Web的活跃与冻结，冻结态的Web处于后台不会生产Buffer，可保证功耗收益。当开发者[预渲染Web页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-offline-mode#预渲染web页面)或主动调用了preloadItems()等方法时，建议在Web容器中添加onFirstMeaningfulPaint()回调，确保Web离线加载时，在完成第一次页面渲染之后进入冻结状态，既能保证进入预渲染Web时能够快速打开第一帧内容，也能保证其后台不产生冗余Buffer。

```TypeScript
@Component
struct MyWebComponent {
  private src: string = ""
  private controller1: webview.WebviewController = new webview.WebviewController();
  shouldDraw: boolean = true;
  build() {
    Web({ src: this.src, controller: this.controller1 })
      .onPageBegin(() => {
        console.log(this.src, "webpage is onActive")
        this.controller1.onActive();
      })

      .onFirstMeaningfulPaint(() => {
        if (!this.shouldDraw) {
          return;
        }
        console.log(this.src, "webpage is onInactive")
        this.controller1.onInactive()
        this.shouldDraw = false
      })
  }
}
```

> 注意
>
> Tab是一种较为特殊的加载结构，Tab默认的切换动效会将路径中的TabContent进行构建，此时位于路径TabContent中的Web组件，会由于隐式动效的特性无法响应可见性回调。对于使用了Tab+Web的开发者，推荐在接入onFirstMeaningfulPaint()方法首帧冻结的基础上，主动调用[preloadItems()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-tabs#preloaditems12)方法对Tabs进行预加载。若不进行预加载，需确保onPageBegin()方法中，不将controller设置为活跃状态。

## 自绘制组件空跑优化案例

### 问题现象

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/-Y2dPuzaTk2FyyLBi3OxBA/en-us_image_0000003600142158.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=F122522FBC1F035CFD351C4AF2055A22E3968C45FBA37D0C1E1E3CE6C44C48C1)

上图展示了一个位于可滑动列表中的Video组件从屏幕外滑动至屏幕内的应用场景。其中"1"处的信息代表页面滑动的时机，"2"处的信息表明，视频的硬解码进程一直持续着产生。观察"3""4"两处的差异可以发现，当Video组件位于屏幕外时，由于Buffer的持续生产造成了RSUni持续ReleaseBuffer，引发空跑问题。原则上，开发者所使用的自绘制图层需要对其ArkUI载体（如Video、XComponent等）添加充分的事件监听，确保其不再需要显示时，从Buffer生产的源头上停止。

### 优化思路

```TypeScript
@Component
export struct MyVideoComponent {
  @State videoSrc: Resource | string = $r('app.media.test_video');
  private controller: VideoController = new VideoController();


  build() {
    Column() {
      Video({
        src: this.videoSrc,
        controller: this.controller,

      })
        .width(300)
        .height(200)
        .onPrepared(() => {
          this.controller.start();
        })
        // Ensure the video component plays when fully visible and stops when completely invisible
        .onVisibleAreaChange([0.0], (isExpanding: boolean, currentRatio: number) => {
          if (isExpanding && currentRatio >= 1.0) {
            console.info('Component is completely visible.');
            if (this.controller) {
              this.controller.start();
            }
          }
          if (!isExpanding && currentRatio <= 0.0) {
            console.info('Component is completely invisible.');
            if (this.controller) {
              this.controller.pause();
            }
          }
        })
    }
  }
}
```

如上代码所示，开发者可利用可见性监听，判断当前呈现自绘制内容的ArkUI组件是否位于显示范围，通过控制Video.controller，控制视频在可见时播放，不可见时停止。

## 自绘制图层GPU重绘问题低功耗建议

### 问题现象

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/VyOHuCzaQ12oUiM-U1Saeg/en-us_image_0000003600201700.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6B08AE0AFD9C5D9A65191F5B302773B7EF0A696E30F1346923BD8D46CA71C81)

对于使用了自绘制图层的应用页面而言，开发者还需要考虑该自绘制图层与当前页面中已有的图层如DisplayNode之间的交叠关系。理想情况下，自绘制图层完成生产后，如果无需与其他图层产生更多叠加计算时，无需交由RSUniRender线程重新处理，可直接交由RSHardware显示，这种显示方式可称之为"直通"。反之，如果开发者对承载自绘制组件的容器设定了一些图形绘制效果，例如模糊、透明、提亮等，那么RSUniRender需要将已经渲染好的Buffer，与作为背景的DisplayNode进行交叠计算。在这种情况下，自绘制图层不得不在RSUniRender中提前释放Buffer，将自绘制图层的内容由GPU进行重绘，并重新作为DisplayNode的一部分，再交由RSHardware进行显示，这种现象可称之为"GPU重绘"问题。
> 警告
>
> GPU重绘问题对功耗的影响巨大，且多数情况下，开发者所设置的背景色、透明度等属性实际带来的显示效果在自绘制图层的覆盖下，效果并不明显。由于自绘制图层的生产本身也会消耗较多CPU和GPU的计算资源，持续性的GPU重绘将会占据更高的计算资源，引起明显发热。特别地，对于Web、XComponent等容器，不建议开发者主动设置背景色与透明度。

以下是一些常见的"GPU重绘"问题的根因。

* filter效果：自绘制图层本身或与之相交叠的组件具有filter效果，包括模糊、提亮、blendMode等效果，导致图层需要重新GPU计算。

* 背景颜色：图层背景颜色带透明度，导致合成时不得不与其他图层做叠加计算。

* 图层格式：当前系统的直通绘制，不支持非HEBC格式且旋转的buffer直接在线合成，对于视频播放、通话、会议场景，建议开发者参考[如何主动关闭CPU访问窗口缓冲区数据降低功耗](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-arkgraphics-2d-14)进行优化（适配HEBC格式）。HEBC格式的图层本身在绘制时对CPU更加友好，可以带来更好的功耗表现，减少发热风险。

### 问题定位

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/9J0dMZl-RYiAZQqpEd2DDA/en-us_image_0000003600082212.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=C705369F805D0A93F6D48E2F7257A45E67B4199A4148490C2A31D2069E70688E)

开发者可以搜索"DrawImage"判断有无GPU重绘问题产生，如上图，给一个纯净的适配播放图层设置了一个透明度，进而引发GPU重绘问题发生，开发者可根据以下几个Trace点定位问题：

1. H:AcquireBuffer name: Surface queueId: 6605659702100：对应自绘制图层Buffer获取时机。

2. H:RSBaseRenderEngine::DrawImage(GPU) targetColorGamut=4："DrawImage(GPU)"表明存在GPU重绘现象，targetColorGamut=4表明该Surface在合成时，有四个buffer的内容，其中固定存在的三个Buffer分别是Display和两个固定圆角图层，当该值大于3时，表明有其他来源的Buffer进行了重绘进入了DisplayNode。

3. H:ReleaseBuffer name: Surface queueId: 6605659702100 seq: 100801225：Buffer在RSUni中释放，此时Buffer的内容已经在DisplayNode中，Buffer重新流入BufferQueue。

4. H:ReleaseBuffer name: DisplayNode queueId: 6605659701285 seq: 100798111：DisplayNode在RSHardware中释放。

> 说明
>
> 在上图所示的案例中，观察发现render_service里既没有ProcessCommandUni、也没有Animate的有效信息，表明此时DisplayNode并无实际刷新任务执行。但由于GPU重绘问题的存在，DisplayNode也会全程参与Buffer轮转过程，并产生图层计算功耗。

### 优化思路

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/2xtJQ089SzSIuMfqj6hrKA/en-us_image_0000003600142159.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BC3E36D5B063E4FE55A151A4E2647536619C7AD43B2F5FFA0E999D979C7A2CC)

如上图，开发者可以使用HiSmartPerf的RS树工具查看可疑节点，在OtherModifier位置可以查看到来自pid进程58867，为该节点添加了一个0.4的Alpha透明度，结合该信息可进一步定位到对应的代码片段，如下图代码，注释掉透明度效果后问题不复现。

```TypeScript
@Component
export struct MyVideoComponent_opacity {
  @State videoSrc: Resource | string = $r('app.media.test_video');
  private controller: VideoController = new VideoController();


  build() {
    Column() {
      Video({
        src: this.videoSrc,
        controller: this.controller,

      })
        .width(300)
        .height(200)
        // .opacity(0.4) Comment out this code to avoid GPU redraw
        .onPrepared(() => {
          this.controller.start();
        })
    }
  }
}
```

修改好的Trace表现如下图所示，在直通情况下，自绘制图层在图中"1"处获取Buffer，"2"处释放Buffer，无需交由RSUniRender进行重绘计算，也没有DisplayNode的刷新显示，达到预期的低功耗效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/YRqKjI0TRzqqBKJs9U5BBA/en-us_image_0000003600201701.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=07D302332F7DD215BF869DA239F85FC0BCA63575D9B186CE2948AC4A79A42EA4)
> 说明
>
> 以下效果会导致自绘制图层GPU重绘，非必要显示效果，不建议开发者接入：
>
> * 使用[opacity](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-opacity#opacity18)属性，给自绘制组件设置透明度。
>
> * 使用[foregroundEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-effect#foregroundeffect)实现前景模糊，[blur](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#blur)实现背景模糊。
>
> * 使用[grayscale](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#grayscale)，实现灰阶效果。
>
> * 使用[lightUpEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-image-effect#lightupeffect12)，强行对图层进行压暗提亮。
>
> * 对于Web、XComponent组件，设置背景色为黑色不透明，或不主动设置[backgroundColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background#backgroundcolor)属性。

