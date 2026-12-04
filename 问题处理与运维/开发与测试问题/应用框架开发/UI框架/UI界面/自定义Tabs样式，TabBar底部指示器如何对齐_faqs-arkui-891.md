# 自定义Tabs样式，TabBar底部指示器如何对齐

## 问题现象

自定义TabBar，如何实现底部指示器（图中文字"页签2"下面的蓝色小横杠）的对齐？问题现象如下图：

## 背景知识

* [选项卡Tabs介绍](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-navigation-tabs)：用于了解Tab组件的构成（TabBar、TabContent）。
* [组件区域变化事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-area-change-event)：可以通过该事件，计算TabBar的相对位置。oldValue返回目标元素变化之前的宽高以及目标元素相对父元素和页面左上角的坐标位置。newValue返回目标元素变化之后的宽高以及目标元素相对父元素和页面左上角的坐标位置。
* 滚动组件通用事件[onDidScroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scrollable-common#ondidscroll12)：滚动组件滑动时触发，返回当前帧滑动的偏移量和当前滑动状态。

## 解决方案

|名称|方案一|方案二|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|实现逻辑|多个底部指示器，底部指示器与标签捆绑，通过标签切换来控制底部指示器的显示与隐藏。|一个底部指示器，根据实际交互跟随标签移动。|
|方案优点|实现简单。|交互体验好。|
|原理图示|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/o9PGILOzRY6wzCOElGRslw/zh-cn_image_0000002628399642.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E415308EF655C6F7FA847C9DDA30F8DD2F24D42E92AAA0D14CEE20825AA90AA "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/OlwBlgmLRF-UvylIRYcFAQ/zh-cn_image_0000002658798909.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=0392D8DE5E3178EF8E48FCCC197B1C36AB13BB1BFCA0BE53482E8E328BDAF7D5 "点击放大")|
|效果图示|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/TwYLt3ExSWmtB5ZT_JJDNg/zh-cn_image_0000002628559548.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=212D85AD5F5F7D0F2B2A878F17EDEF7E5BEAAD22CEB99D0978A3150B94F1773C "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/FXMEYcPPQ3y52djmqdMGVg/zh-cn_image_0000002658918859.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=74F5A614FE667796550BA98016E87D689FC4CEDB287332384D21F9ACFBA1E767 "点击放大")|

* **方案一** ：设置Tabs本身的TabBar高度为0，使用List实现自定义页签，在List的每个子项中定义页签名和底部指示器，并实现自定义页签和Tabs切换的联动。

  ```ts
  @Entry
  @Component
  struct TabSolution1 {
    tabArray: Array<number> = [0, 1, 2, 3, 4];
    @State focusIndex: number = 0;
    index: number = 0;
    private controller: TabsController = new TabsController();
    indicatorWidth: number = 50;
    private scrollerForScroll: Scroller = new Scroller();


    // 单独的页签
    @Builder
    myTabBar(tabName: string, tabItem: number, tabIndex: number) {
      Row({ space: 20 }) {
        Column() {
          Text(tabName + tabItem)
            .fontSize(18)
            .fontColor(tabIndex === this.focusIndex ? '#0A59F7' : Color.Black)
            .id(tabIndex.toString());
        // 资源文件需自行替换，可以替换为三角图片
          Column()
            .width(20)
            .height(4)
            .backgroundColor('#0A59F7')
            .visibility(tabIndex === this.focusIndex ? Visibility.Visible : Visibility.Hidden);
        };
      }
      .justifyContent(FlexAlign.Center)
      .constraintSize({ minWidth: 35 })
      .width(100)
      .height(38)
      .onClick(() => {
        this.controller.changeIndex(tabIndex);
        this.focusIndex = tabIndex;
      })
    }


    @Builder
    sideComponent(textName: string) {
      Row({ space: 20 }) {
       // 可以根据需要自行替换
        Text(textName).fontSize(18);
      }
      .justifyContent(FlexAlign.Center)
      .constraintSize({ minWidth: 35 })
      .height(27)
      .backgroundColor('#FFFFFF');
    }


    build() {
      Column() {
        Stack({ alignContent: Alignment.TopStart }) {
          // List自定义页签
          Column() {
            Row({ space: 8 }) {
              List({ space: 20, initialIndex: 0, scroller: this.scrollerForScroll }) {
                ForEach(this.tabArray, (item: number, index: number) => {
                  ListItem() {
                    this.myTabBar('页签 ', item, index);
                  };
                }, (item: string) => item);
              }
              .listDirection(Axis.Horizontal)
              .height(30)
              .width('80%')
              .friction(0.6)
              .alignListItem(ListItemAlign.Start)
              .scrollBar(BarState.Off)
              .width('80%')
              .backgroundColor('#FFFFFF');


              this.sideComponent('更多');
            }
            .alignItems(VerticalAlign.Bottom)
            .width('100%')
            .backgroundColor('#FFFFFF');
          }
          .alignItems(HorizontalAlign.Start)
          .width('100%');
        }
        .height(40)
        .width('100%')
        .backgroundColor('#FFFFFF');


        Tabs({ barPosition: BarPosition.Start, controller: this.controller }) {
          ForEach(this.tabArray, (item: number) => {
            TabContent() {
              Text('这是TabContent ' + item + ' 的内容')
                .height(300)
                .width('100%')
                .textAlign(TextAlign.Center)
                .fontSize(30);
            }
            .backgroundColor('#F1F3F5');
          }, (item: string) => item);
        }
        .width('100%')
        .barHeight(0)
        .animationDuration(100)
        .onChange((index: number) => {
          this.focusIndex = index;
          this.scrollerForScroll.scrollToIndex(index - 1, true);
        });
      }
      .height('100%');
    }
  }

  ```

* **方案二** ：底部指示器对齐一共有四种情况处理，初始位置、TabBar切换（不涉及页签滑动，即在当前显示区域内切换页签的场景）、TabBar切换（涉及滑动，即切换到在显示区域显示不全的页签）、仅滑动（不涉及页签切换）。
  * **初始位置** ：因为保持了初始位置与页签0对齐且底部指示器与页签的宽度相同，只需要通过onAreaChange事件拿到新位置的X坐标，然后让底部指示器左侧外边距的大小等于该值即可。

    |名称|图片说明|
    |:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    |偏移量计算|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/HAo0Bma3SWGSIWlzuLP8jg/zh-cn_image_0000002628399644.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D1AC56263B7B1D9B344C1CD616D56CE87674E3AD3DB4E2AB8B81587A2260A0C "点击放大")|
    |运行效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/TELuLVqBTuaBxtCcbuEeOA/zh-cn_image_0000002658798911.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8C8726909FA184F23892C80213D293C33F35D772D0475E83409F61A995202B8 "点击放大")|

    ```ts
    // 单独的页签
    @Builder
    myTabBar(tabName: string, tabItem: number, tabIndex: number) {
      Row({ space: 20 }) {
        Text(tabName + tabItem)
          .fontSize(18)
          .fontColor(tabIndex === this.focusIndex ? '#0A59F7' : Color.Black)
          .id(tabIndex.toString())
          .onAreaChange((oldValue: Area, newValue: Area) => {
            console.debug(`oldValue:${JSON.stringify(oldValue)}, newValue:${JSON.stringify(newValue)}`);
         // 初始位置：底部指示器
            if (this.focusIndex === tabIndex && (this.indicatorLeftMargin === 0 || this.indicatorWidth === 0)) {
              if (newValue.position.x !== undefined) {
                let positionX = Number.parseFloat(newValue.position.x.toString());
                let preMarginLeft = this.indicatorLeftMargin;
                this.indicatorLeftMargin = Number.isNaN(positionX) ? 0 : positionX;
                console.info(`【页签的onAreaChange】preMarginLeft:${preMarginLeft},nowMarginLeft: ${this.indicatorLeftMargin}`);
              }
              let width = Number.parseFloat(newValue.width.toString());
              this.tabWidth = Number.isNaN(width) ? 0 : width;
              this.indicatorWidth = this.tabWidth;
            }
          });
      }
      .justifyContent(FlexAlign.Center)
      .constraintSize({ minWidth: 35 })
      .width(100)
      .height(30)
      .onClick(() => {
        this.controller.changeIndex(tabIndex);
        this.focusIndex = tabIndex;
      })
      .backgroundColor('#FFFFFF');
    }

    ```

  * **TabBar切换（不涉及滑动）** ：在Tabs的onAnimationStart和onAnimationEnd事件，通过getInspectorByKey(id:string)方法获取页签距离左侧的偏移量和页签的宽度，接着进行单位转换（px转vp），最后给到底部指示器。

    |名称|图片说明|
    |:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    |偏移量计算|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/n1JAgFv0TQGPWQLnpNYCSg/zh-cn_image_0000002628559550.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=50CE2F4468F3A9A0215E4125C8183E2E95C6847637A269033079DD74DF10B0AB "点击放大")|
    |运行效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/UlPkAqjJRJCdkAJiF5f31g/zh-cn_image_0000002658918863.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=70570CDDF71C390E80FFF04DF144CFD4D84A44D62C71A9FFF72058D85466190F "点击放大")|

    ```ts
    Tabs({ barPosition: BarPosition.Start, controller: this.controller }) {
      ForEach(this.tabArray, (item: number) => {
        TabContent() {
          Text('这是TabContent ' + item + ' 的内容')
            .height(300)
            .width('100%')
            .textAlign(TextAlign.Center)
            .fontSize(30);
        }
        .backgroundColor('#F1F3F5');
      }, (item: string) => item);
    }
    .onAreaChange((oldValue: Area, newValue: Area) => {
      console.debug(`oldValue:${JSON.stringify(oldValue)}, newValue:${JSON.stringify(newValue)}`);
      let width = Number.parseFloat(newValue.width.toString());
      this.tabsWidth = Number.isNaN(width) ? 0 : width;
    })
    .width('100%')
    .barHeight(0)
    .animationDuration(100)
    .onChange((index: number) => {
      this.focusIndex = index;
      this.scrollerForScroll.scrollToIndex(index - 1, true);
    })
    .onAnimationStart((index: number, targetIndex: number, event: TabsAnimationEvent) => {
      console.debug(`index:${index}, event:${JSON.stringify(event)}`);
    // 切换动画开始时触发该回调。下划线跟着页面一起滑动
      this.focusIndex = targetIndex;
      let targetIndexInfo = this.getTextInfo(targetIndex);
      this.startAnimateTo(this.animationDuration, targetIndexInfo.left, targetIndexInfo.width);
    })
    .onGestureSwipe((index: number, event: TabsAnimationEvent) => {
     // 在页面跟手滑动过程中，逐帧触发该回调。
      let currentIndicatorInfo = this.getCurrentIndicatorInfo(index, event);
      this.focusIndex = currentIndicatorInfo.index;
      this.indicatorLeftMargin = currentIndicatorInfo.left;
      this.tabWidth = currentIndicatorInfo.width;
      this.indicatorWidth = currentIndicatorInfo.width;
    });
    ```

    ```ts
    // 获取页签信息，返回距左侧偏移量和页签宽度
    private getTextInfo(index: number): Record<string, number> {
      try {
        const rect = this.getUIContext().getComponentUtils().getRectangleById(index.toString());
        return {
          'left': this.getUIContext().px2vp(rect.windowOffset.x),
          'width': this.getUIContext().px2vp(rect.size.width)
        };
      } catch (error) {
        return { 'left': 0, 'width': 0 };
      }
    }


    private getCurrentIndicatorInfo(index: number, event: TabsAnimationEvent): Record<string, number> {
      let nextIndex = index;
      if (index > 0 && event.currentOffset > 0) {
        nextIndex--;
      } else if (index < this.tabArray.length && event.currentOffset < 0) {
        nextIndex++;
      }
      let indexInfo = this.getTextInfo(index);
      let nextIndexInfo = this.getTextInfo(nextIndex);
      let swipeRatio = Math.abs(event.currentOffset / this.tabsWidth);
      let currentIndex = swipeRatio > 0.5 ? nextIndex : index; // 页面滑动超过一半，tabBar切换到下一页。
      let currentLeft = indexInfo.left + (nextIndexInfo.left - indexInfo.left) * swipeRatio;
      let currentWidth = indexInfo.width + (nextIndexInfo.width - indexInfo.width) * swipeRatio;
      return { 'index': currentIndex, 'left': currentLeft, 'width': currentWidth };
    }


    // 动画效果（使底部指示器与页签同步移动）
    private startAnimateTo(duration: number, leftMargin: number, width: number) {
      this.getUIContext().animateTo({
        duration: duration,// 动画时长
        curve: Curve.Linear,// 动画曲线
        iterations: 1, // 播放次数
        playMode: PlayMode.Normal,// 动画模式
        onFinish: () => {
          console.info('play end');
        }
      }, () => {
        this.indicatorLeftMargin = leftMargin;
        this.tabWidth = width;
        this.indicatorWidth = width;
      });
    }
    ```

  * **TabBar切换（涉及滑动）** ：底部指示器根据方案二的第二步流程（即TabBar切换且不涉及滑动的场景）设置到对应页签下，然后通过onDidScroll事件跟随页签一起移动。伪代码：第一步是底部指示器左侧偏移量等于目标页签距离左侧的偏移量，第二步即由第一步得到的偏移量减去滑动偏移量。

    |名称|图片说明|
    |:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    |偏移量计算|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/95tY8hF2SmiAGfExXLWIbA/zh-cn_image_0000002628399646.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=6330B7789F79507A1C7AAE16D349235B2C8CC0FD3BE9316A1EAECD6FB2132500 "点击放大")|
    |运行效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/MEcIMG5xQb2kWi9cqfvwjw/zh-cn_image_0000002658798913.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D44BFEF28B460411960F156F8C7FEB022B460A8B4F2CA73A98B0DA331F99809)|

    ```ts
    List({ space: 20, initialIndex: 0, scroller: this.scrollerForScroll }) {
      ForEach(this.tabArray, (item: number, index: number) => {
        ListItem() {
          this.myTabBar('页签 ', item, index);
        };
      }, (item: string) => item);
    }
    .listDirection(Axis.Horizontal)
    .height(30)
    .width('80%')
    .friction(0.6)
    .alignListItem(ListItemAlign.Start)
    .scrollBar(BarState.Off)
    .width('80%')
    .backgroundColor('#FFFFFF')
    .onDidScroll((xOffset: number) => {
    // 场景三，跟随页签一起移动
      this.indicatorLeftMargin -= xOffset;
    });
    ```

  * **仅滑动（不涉及切换）** ：通过onDidScroll事件跟随TabBar一起移动。

    |名称|图片说明|
    |:----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    |偏移量计算|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/urAmatfhTOGj8Og-ysBJzg/zh-cn_image_0000002628559552.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D8A4BC0AC3C90C6F4BCED6FD4ED7C7FC496098315DC6F9120B06158DFCB3630 "点击放大")|
    |运行效果|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/U2cQnikFQ8a7EmulAnQTfg/zh-cn_image_0000002658918865.png?HW-CC-KV=V1&HW-CC-Date=20261201T073111Z&HW-CC-Expire=31536000000&HW-CC-Sign=1211D23D81F52F23CA0C56930FB724BBAE91E15BB939FC0D6F92595784D4D801 "点击放大")|

    该情况实现的代码同上述 **TabBar切换（涉及滑动）** 实现代码一致。
  * 方案二完整示例参考如下：

    ```ts
    @Entry
    @Component
    struct TabSolution2 {
      tabArray: Array<number> = [0, 1, 2, 3, 4];
      @State focusIndex: number = 0;
      private controller: TabsController = new TabsController();
      animationDuration: number = 300;
      @State indicatorLeftMargin: number = 0;
      @State indicatorWidth: number = 0;
      private tabsWidth: number = 0;
      private tabWidth: number = 0;
      private scrollerForScroll: Scroller = new Scroller();


      // 单独的页签
      @Builder
      myTabBar(tabName: string, tabItem: number, tabIndex: number) {
        Row({ space: 20 }) {
          Text(tabName + tabItem)
            .fontSize(18)
            .fontColor(tabIndex === this.focusIndex ? '#0A59F7' : Color.Black)
            .id(tabIndex.toString())
            .onAreaChange((oldValue: Area, newValue: Area) => {
              console.debug(`oldValue:${JSON.stringify(oldValue)}, newValue:${JSON.stringify(newValue)}`);
             // 初始位置：底部指示器
              if (this.focusIndex === tabIndex && (this.indicatorLeftMargin === 0 || this.indicatorWidth === 0)) {
                if (newValue.position.x !== undefined) {
                  let positionX = Number.parseFloat(newValue.position.x.toString());
                  let preMarginLeft = this.indicatorLeftMargin;
                  this.indicatorLeftMargin = Number.isNaN(positionX) ? 0 : positionX;
                  console.info(`【页签的onAreaChange】preMarginLeft:${preMarginLeft},nowMarginLeft: ${this.indicatorLeftMargin}`);
                }
                let width = Number.parseFloat(newValue.width.toString());
                this.tabWidth = Number.isNaN(width) ? 0 : width;
                this.indicatorWidth = this.tabWidth;
              }
            });
        }
        .justifyContent(FlexAlign.Center)
        .constraintSize({ minWidth: 35 })
        .width(100)
        .height(30)
        .onClick(() => {
          this.controller.changeIndex(tabIndex);
          this.focusIndex = tabIndex;
        })
        .backgroundColor('#FFFFFF');
      }


      @Builder
      sideComponent(textName: string) {
        Row({ space: 20 }) {
          Text(textName).fontSize(18);
        }
        .justifyContent(FlexAlign.Center)
        .constraintSize({ minWidth: 35 })
        .height(30)
        .backgroundColor('#FFFFFF');
      }


      build() {
        Column() {
          Stack({ alignContent: Alignment.TopStart }) {
          // List自定义页签
            Column() {
              Row({ space: 8 }) {
                List({ space: 20, initialIndex: 0, scroller: this.scrollerForScroll }) {
                  ForEach(this.tabArray, (item: number, index: number) => {
                    ListItem() {
                      this.myTabBar('页签 ', item, index);
                    };
                  }, (item: string) => item);
                }
                .listDirection(Axis.Horizontal)
                .height(30)
                .width('80%')
                .friction(0.6)
                .alignListItem(ListItemAlign.Start)
                .scrollBar(BarState.Off)
                .width('80%')
                .backgroundColor('#FFFFFF')
                .onDidScroll((xOffset: number) => {
                // 场景三，跟随页签一起移动
                  this.indicatorLeftMargin -= xOffset;
                });


                this.sideComponent('更多');
              }
              .alignItems(VerticalAlign.Bottom)
              .width('100%')
              .backgroundColor('#FFFFFF');
            }
            .alignItems(HorizontalAlign.Start)
            .width('100%');


        // 资源文件需自行替换，可以替换为三角图片
            Column()
              .width(50)
              .height(4)
              .backgroundColor('#0A59F7')
              .margin({ left: this.indicatorLeftMargin, top: 30 });
          }
          .height(40)
          .width('100%')
          .backgroundColor('#FFFFFF');


          Tabs({ barPosition: BarPosition.Start, controller: this.controller }) {
            ForEach(this.tabArray, (item: number) => {
              TabContent() {
                Text('这是TabContent ' + item + ' 的内容')
                  .height(300)
                  .width('100%')
                  .textAlign(TextAlign.Center)
                  .fontSize(30);
              }
              .backgroundColor('#F1F3F5');
            }, (item: string) => item);
          }
          .onAreaChange((oldValue: Area, newValue: Area) => {
            console.debug(`oldValue:${JSON.stringify(oldValue)}, newValue:${JSON.stringify(newValue)}`);
            let width = Number.parseFloat(newValue.width.toString());
            this.tabsWidth = Number.isNaN(width) ? 0 : width;
          })
          .width('100%')
          .barHeight(0)
          .animationDuration(100)
          .onChange((index: number) => {
            this.focusIndex = index;
            this.scrollerForScroll.scrollToIndex(index - 1, true);
          })
          .onAnimationStart((index: number, targetIndex: number, event: TabsAnimationEvent) => {
            console.debug(`index:${index}, event:${JSON.stringify(event)}`);
        // 切换动画开始时触发该回调。下划线跟着页面一起滑动
            this.focusIndex = targetIndex;
            let targetIndexInfo = this.getTextInfo(targetIndex);
            this.startAnimateTo(this.animationDuration, targetIndexInfo.left, targetIndexInfo.width);
          })
          .onGestureSwipe((index: number, event: TabsAnimationEvent) => {
          // 在页面跟手滑动过程中，逐帧触发该回调。
            let currentIndicatorInfo = this.getCurrentIndicatorInfo(index, event);
            this.focusIndex = currentIndicatorInfo.index;
            this.indicatorLeftMargin = currentIndicatorInfo.left;
            this.tabWidth = currentIndicatorInfo.width;
            this.indicatorWidth = currentIndicatorInfo.width;
          });
        }
        .height('100%');
      }


     // 获取页签信息，返回距左侧偏移量和页签宽度
      private getTextInfo(index: number): Record<string, number> {
        try {
          const rect = this.getUIContext().getComponentUtils().getRectangleById(index.toString());
          return {
            'left': this.getUIContext().px2vp(rect.windowOffset.x),
            'width': this.getUIContext().px2vp(rect.size.width)
          };
        } catch (error) {
          return { 'left': 0, 'width': 0 };
        }
      }


      private getCurrentIndicatorInfo(index: number, event: TabsAnimationEvent): Record<string, number> {
        let nextIndex = index;
        if (index > 0 && event.currentOffset > 0) {
          nextIndex--;
        } else if (index < this.tabArray.length && event.currentOffset < 0) {
          nextIndex++;
        }
        let indexInfo = this.getTextInfo(index);
        let nextIndexInfo = this.getTextInfo(nextIndex);
        let swipeRatio = Math.abs(event.currentOffset / this.tabsWidth);
        let currentIndex = swipeRatio > 0.5 ? nextIndex : index; // 页面滑动超过一半，tabBar切换到下一页。
        let currentLeft = indexInfo.left + (nextIndexInfo.left - indexInfo.left) * swipeRatio;
        let currentWidth = indexInfo.width + (nextIndexInfo.width - indexInfo.width) * swipeRatio;
        return { 'index': currentIndex, 'left': currentLeft, 'width': currentWidth };
      }


     // 动画效果（使底部指示器与页签同步移动）
      private startAnimateTo(duration: number, leftMargin: number, width: number) {
        this.getUIContext().animateTo({
          duration: duration, // 动画时长
          curve: Curve.Linear, // 动画曲线
          iterations: 1,// 播放次数
          playMode: PlayMode.Normal, // 动画模式
          onFinish: () => {
            console.info('play end');
          }
        }, () => {
          this.indicatorLeftMargin = leftMargin;
          this.tabWidth = width;
          this.indicatorWidth = width;
        });
      }
    }
    ```

