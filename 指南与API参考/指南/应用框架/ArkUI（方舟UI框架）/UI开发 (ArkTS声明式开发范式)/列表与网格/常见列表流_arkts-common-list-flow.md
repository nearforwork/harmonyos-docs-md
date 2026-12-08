# 常见列表流

## 概述

列表流是采用以"行"为单位进行内容排列的布局形式，每"行"列表项通过文本、图片等不同形式的组合，高效地显示结构化的信息，当列表项内容超过屏幕大小时，可以提供滚动功能。列表流具有排版整齐、重点突出、对比方便、浏览速度快等特点。同时列表流也具有非常广泛的使用场景，例如：应用首页、通讯录、音乐列表、购物清单等。

列表流主要使用[List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)组件，按垂直方向线性排列子组件[ListItemGroup](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-listitemgroup)或[ListItem](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-listitem)，混合渲染任意数量的图文视图，从而构建列表内容。在实际场景中，一般会根据需要，结合其它基础组件，形成相对复杂的交互功能。

本文将介绍以下列表流场景的实现：

* [多类型列表项场景](#多类型列表项场景)
* [Tabs吸顶场景](#tabs吸顶场景)
* [分组吸顶场景](#分组吸顶场景)
* [二级联动场景](#二级联动场景)

## 多类型列表项场景

**场景描述**

List组件作为整个首页长列表的容器，通过ListItem对不同模块进行视图界面定制，常用于门户首页、商城首页等多类型视图展示的列表信息流场景。

本场景以应用首页为例，将除页面顶部搜索框区域的其它内容，放在List组件内部，进行整体页面的构建。进入页面后，下滑刷新模拟网络请求；滑动页面列表内容，景区标题吸顶；滑动到页面底部，上滑模拟请求添加数据。

|页面整体结构图|页面效果图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/P-DrU4kfStyDDHTXY7hEgQ/zh-cn_image_0000002801306656.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=583763E0CED8EF8A2BBB71D07B799F2481E4A18CC512D0B72AA31387289579C7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/IP4yOTTOTm-FozpFy51vXQ/zh-cn_image_0000002801146714.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F4EF61EA851698231E9E78DA115BD4C360BD7951178485DBEA39E70E148D54A)|

**实现原理**

根据列表内部各部分视图对应数据类型的区别，渲染不同的ListItem子组件。

Refresh组件可以进行页面下拉操作并显示刷新动效，List组件配合使用Swiper、Grid等基础组件用于页面的整体构建，再通过List组件的[sticky](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#sticky9)属性、[onReachEnd()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#onreachend)事件和Refresh组件的[onRefreshing()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-refresh#onrefreshing)事件，实现下滑模拟刷新、上滑模拟添加数据及列表标题吸顶的效果。

**开发步骤**

1. 顶部搜索框区域。

   ```ts
   Row() {
     Text($r('app.string.beijing'))
       // ...
     TextInput({ placeholder: $r('app.string.want_search')})
       // ...
     Text($r('app.string.more'))
       // ...
   }
   ```

   实现效果：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/OJvK6NO8Q6GVS6Qww6mTiA/zh-cn_image_0000002829706571.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=5636785263527DA922D27F652AF4C9A95D1B5F6A7ABA89226A50B2832D714060)
2. 在List的第一个ListItem分组中，使用Swiper组件构建页面轮播图内容。

   ```ts
   List({ space: 12 }) {
     ListItem() {
       Swiper() {
         ForEach(this.swiperContent, (item: SwiperType) => {
           Stack({ alignContent: Alignment.BottomStart }) {
             Image($r(item.pic))
           }
         }, (item: SwiperType) => JSON.stringify(item))
       }
       // ...
       .autoPlay(true)
       .duration(1000)
       .curve(Curve.Linear)
       .indicator(
         new DotIndicator()
           .selectedColor(Color.White)
       )
       .itemSpace(10)
       // ...
     }
     // ...
   }
   ```

   实现效果：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/i3idbIXeSfawn8aefyTlnQ/zh-cn_image_0000002829746515.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=40DF30C6AA2EE3282EB42EB32EADD02B8522FD48B36179ED448170C8111B282B)
3. 在List的第二个ListItem分组中，使用Grid组件构建页面网格区域。

   ```ts
   List({ space: 12 }) {
     ListItem() {
       // ...
     }
     ListItem() {
       Grid() {
         ForEach(this.gridTitle, (item: Resource) => {
           GridItem() {
             Column() {
               Image($r('app.media.pic1'))
                 // ...
               Text(item)
                 // ...
             }
           }
         }, (item: Resource) => JSON.stringify(item))
       }
       .rowsGap(16)
       .columnsGap(19)
       .columnsTemplate('1fr 1fr 1fr 1fr 1fr')
       // ...
     }
     // ...
   }
   ```

   实现效果：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/x4y1KEjbR_2uPBBw495yOw/zh-cn_image_0000002829746493.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFF933EEA8290746DE3932579699BB2E77D1975B660FB3729B51C107169A2870)
4. 推荐内容及列表内容的构建。

   ```ts
   @Builder
   scenicSpotDetailBuilder(title: Resource) {
     Column() {
       Image($r('app.media.pic1'))
         // ...
       Column() {
         Text(title)
           // ...
         Text() {
           Span($r('app.string.group_discount'))
             // ...
           Span('999￥')
             // ...
         }
         .margin({ top: 4, bottom: 4 })

         Text() {
           Span($r('app.string.group_discount'))
           Span('1999￥')
         }
         // ...
       }
       // ...
     }
   }
   ```

   ```ts
   List({ space: 12 }) {
     ListItem() {
       // ...
     }
     ListItem() {
       // ...
     }
     ListItem() {
       Row() {
         Image($r('app.media.pic1'))
           // ...
         Image($r('app.media.pic1'))
           // ...
       }
       // ...
     }

     ForEach(this.scenicSpotTitle, (item: Resource) => {
       ListItemGroup({ header: this.scenicSpotHeader(item) }) {
         ForEach(this.scenicSpotArray, (scenicSpotItem: Resource) => {
           ListItem() {
             this.scenicSpotDetailBuilder(scenicSpotItem);
           }
         }, (scenicSpotItem: Resource) => JSON.stringify(scenicSpotItem))
       }
       .borderRadius(this.borderRadiusVal)
     }, (item: Resource) => JSON.stringify(item))

     // ...
   }
   ```

   实现效果：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/qvYBtS1UQMGvfm_2Rshppw/zh-cn_image_0000002801306658.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=15926B938FB1A7BB79AA4E1A4D2BF8BADE0CA3BD9D8DFA457B725A0DEDFE4197)
5. 将构建好的页面内容，放在Refresh组件内部，并给List和Refresh组件添加对应的[onReachEnd()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#onreachend)和[onRefreshing()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-refresh#onrefreshing)回调，实现下拉模拟刷新和上滑添加列表数据的效果。

   ```ts
   Row() {
     // ...
   }
   // ...

   Refresh({ refreshing: $$this.isRefreshing }) {
     List({ space: 12 }) {
       ListItem() {
         // ...
       }
       ListItem() {
         // ...
       }
       ListItem() {
         // ...
       }

       ForEach(this.scenicSpotTitle, (item: Resource) => {
         // ...
       }, (item: Resource) => JSON.stringify(item))

       ListItem() {
         Row() {
           if (!this.noMoreData) {
             LoadingProgress()
               // ...
           }
           Text(this.noMoreData ? $r('app.string.no_more_data') : $r('app.string.loading_more'))
         }
         // ...
       }
       // ...
     }
     // ...
     .onReachEnd(() => {
       if (this.scenicSpotArray.length >= 20) {
         this.noMoreData = true;
         return;
       }
       setTimeout(() => {
         this.scenicSpotArray.push('scenic area' + (this.scenicSpotArray.length + 1));
       }, 500)
     })
   }
   .onRefreshing(() => {
     this.isRefreshing = true;
     setTimeout(() => {
       this.scenicSpotArray =
         this.scenicSpotArray = ['scenic area 1', 'scenic area 2', 'scenic area 3', 'scenic area 4', 'scenic area 5'];
       this.noMoreData = false;
       this.isRefreshing = false;
     }, 2000)
   })
   ```

**实现效果**

|模拟下拉刷新+标题吸顶效果|上滑加载更多效果|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/pN67XD4fS5if6y7QMZtOCw/zh-cn_image_0000002801146716.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=F59029783FC26336812036A729D7886F3A5BACB417FBBD9DE6F7EE9F7EDBC680)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/ZV_ispbsRjubfcqq3ICC7g/zh-cn_image_0000002829706573.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFBC31B9F1AD5944C056573E94820FDF6CCEC4ACCEA9CEFEE4190332E83BE577)|

## Tabs吸顶场景

**场景描述**

Tabs嵌套List的吸顶效果，常用于新闻、资讯类应用的首页。

本场景以Tabs页签首页内容为例，在首页TabContent的内容区域使用List组件配合其它组件，构建下方列表数据内容。进入页面后，向上滑动内容，中间Tabs页签区域实现吸顶展示的效果。

|页面整体结构图|页面效果图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/rIboFZDgT06MhAvbloGO9g/zh-cn_image_0000002829746517.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B960574EB14364BEB03DC3D67C886AC5A0B38F2CDE6C31A799754DF8C7835F8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/zBdcF1qNSemeimYugX1uCA/zh-cn_image_0000002801306660.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=964CD95E417CF8846EDBDD773A21F38B20380685E3F008DDEA73E0DB1BA493A8)|

**实现原理**

Tabs组件可以在页面内快速实现视图内容的切换，让用户能够聚焦于当前显示的内容，并对页面内容进行分类，提高页面空间利用率。

通过Tabs组件，配合使用Stack、Scroll、Search以及List等基础组件构建完整页面，再使用List组件的[nestedScroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#nestedscroll10)属性，结合calc计算高度，实现中间Tabs页签区域吸顶展示的效果。

**开发步骤**

1. 构建Tabs的自定义tabBar内容。

   ```ts
   @Builder
   tabBuilder(img: Resource, title: Resource, index: number) {
     Column() {
       Image(img)
         // ...
         .fillColor(this.currentIndex === index ? '#0a59f7' : '#66000000')
       Text(title)
         // ...
         .fontColor(this.currentIndex === index ? '#0a59f7' : '#66000000')
     }
     // ...
     .onClick(() => {
       this.currentIndex = index;
       this.tabsController.changeIndex(this.currentIndex);
     })
   }
   ```

   ```ts
   Tabs({ barPosition: BarPosition.End, controller: this.tabsController }) {
     TabContent() {
       // ...
     }
     .tabBar(this.tabBuilder($r('app.media.mine'), $r('app.string.tabBar1'), 0))

     // ...
   }
   // ...
   .onChange((index: number) => {
     this.currentIndex = index;
   })
   ```

   实现效果：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/jPpaV0qXQ92GHryvOsrsLQ/zh-cn_image_0000002801146718.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=94CAE2F19ECFEF985B63DFB57A95CECD542E306C4840757F3AF8AF9521CE8151)
2. 构建顶部搜索区域。

   ```ts
   Row() {
     Image($r('app.media.app_icon'))
       // ...
     Search({
       placeholder: $r('app.string.want_search'),
     })
       .searchButton('search', { fontSize: 14 })
       // ...
     Text($r('app.string.search'))
       // ...
   }
   ```

   实现效果：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/ack25gUIThqBY5D-e6xGTw/zh-cn_image_0000002829706575.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A7C9D47EE89594961CC1A3AC6F7B6D3E7BC8B6C4BA9DBD47E492E4AC481437C)
3. 图片占位区域、自定义导航内容及列表内容构建。

   ```ts
   Scroll(this.scrollController) {
     Column() {
       Image($r('app.media.pic5'))
         // ...

       Column() {
         Row({ space: 16 }) {
           ForEach(this.tabArray, (item: string, index: number) => {
             Text(item)
               .fontColor(this.currentTabIndex === index ? '#0a59f7' : Color.Black)
               .onClick(() => {
                 this.contentTabController.changeIndex(index);
                 this.currentTabIndex = index;
               })
           }, (item: string) => item)
         }
         // ...

         Tabs({ barPosition: BarPosition.Start, controller: this.contentTabController }) {
           TabContent() {
             List({ space: 10, scroller: this.listScroller }) {
               CustomListItem({
                 imgUrl: $r('app.media.pic1'),
                 title: $r('app.string.manager_content')
               })
               // ...
             }
             // ...
           }
           .tabBar('follow')
           // ...
         }
         // ...
       }
       // ...
     }
   }
   // ...
   .scrollBar(BarState.Off)
   ```

   实现效果：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/HcgEWrKdQ_eQMUGp7qZ6Mg/zh-cn_image_0000002829746519.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EA5EC0F042A90A6B8775A3230EA060DFD5393CE29C0D26753766BCACB94C0ED)
4. 给List组件添加的[nestedScroll](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#nestedscroll10)属性，结合calc计算实现中间自定义Tab页签区域吸顶展示的效果。

   ```ts
   Tabs({ barPosition: BarPosition.Start, controller: this.contentTabController }) {
     TabContent() {
       List({ space: 10, scroller: this.listScroller }) {
         // ...
       }
       // ...
       .nestedScroll({
         scrollForward: NestedScrollMode.PARENT_FIRST,
         scrollBackward: NestedScrollMode.SELF_FIRST
       })
     }
     .tabBar('follow')
     // ...
   }
   .barHeight(0)
   .height('calc(100% - 100vp)')
   .onChange((index: number) => {
     this.currentTabIndex = index;
   })
   ```

**实现效果**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/iK4GF70VQHGYdnstwVGbiQ/zh-cn_image_0000002801306662.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEDC430D29632BA19ACFB7B41CF5170CD474955FB91BD568ADAE37260536781A)

## 分组吸顶场景

**场景描述**

双列表同向联动，右边字母列表用于快速索引，内容列表根据首字母进行分组，常用于通讯录、城市选择、分组选择等页面。

本场景以城市列表页面为例，左侧城市列表数据和右侧字母导航数据通过List组件来展示，并通过Stack组件使两个列表数据分层显示。在进入页面后，通过滑动左侧城市列表数据，列表字母标题吸顶展示，对应右侧字母导航内容高亮显示；点击右侧字母导航内容，左侧城市列表展示对应内容。

|页面整体结构图|页面效果图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/XRGGKJdGRw6zEkuohysV_A/zh-cn_image_0000002801146720.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7828B211B55A3A7B276981A610F2876BE2638F1D1685366F728C7604AC57377)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/GajhZ0icRDy5-x8cCHcDuw/zh-cn_image_0000002829706577.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B9370EE558018D1989A1782CA2AE974C006F6E6DCEC16D9B79116EEEBD90D99)|

**实现原理**

左侧List作为城市列表，右侧List为城市首字母快捷导航列表，通过ListItem对对应数据进行渲染展示，并使用Stack堆叠容器组件，字母导航列表覆盖城市列表上方，再给对应List添加[sticky](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#sticky9)属性和[onScrollIndex()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#onscrollindex)方法，实现两个列表数据间的联动效果。

**开发步骤**

1. 城市列表使用ListItemGroup，对"当前城市""热门城市""城市数据"进行分组，并通过ListItem展示每个分组中的具体数据。

   ```ts
   @Builder
   textContent(content: string) {
     Text(content)
       // ...
   }
   ```

   ```ts
   List({ scroller: this.cityScroller }) {
     ListItemGroup({ header: this.itemHead($r('app.string.current_city')) }) {
       ListItem() {
         Text(this.currentCity)
           .width('100%')
           .height(45)
           .fontSize(16)
           .padding({ left: 16, top: 12, bottom: 12 })
           .textAlign(TextAlign.Start)
           .backgroundColor(Color.White)
       }
     }

     ListItemGroup({ header: this.itemHead($r('app.string.popular_cities')) }) {
       ForEach(this.hotCities, (item: string) => {
         ListItem() {
           this.textContent(item);
         }
       }, (item: string) => item)
     }
     .divider({
       strokeWidth: 1,
       color: '#EDEDED',
       startMargin: 10,
       endMargin: 45
     })

     ForEach(this.groupWorldList, (item: string) => {
       ListItemGroup({ header: this.itemHead(item) }) {
         ForEach(this.getCitiesWithGroupName(item), (cityItem: City) => {
           ListItem() {
             this.textContent(cityItem.city);
           }
         }, (cityItem: City) => cityItem.city)
       }
     })
   }
   ```

2. 右侧字母导航列表数据，同样通过List组件进行展示。

   ```ts
   Column() {
     List({ scroller: this.navListScroller }) {
       ForEach(this.groupWorldList, (item: string, index: number) => {
         ListItem() {
           Text(item)
             // ...
         }
       }, (item: string) => item)
     }
   }
   ```

3. 使用堆叠容器组件Stack，将字母导航内容覆盖到城市列表内容上方。

   ```ts
   Stack({ alignContent: Alignment.End }) {
     List({ scroller: this.cityScroller }) {
       // ...
     }
     // ...

     Column() {
       List({ scroller: this.navListScroller }) {
         // ...
       }
     }
     // ...
   }
   ```

4. 最后，给城市列表添加[sticky](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#sticky9)属性实现标题吸顶效果，及添加[onScrollIndex()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#onscrollindex)方法，通过selectNavIndex变量与字母导航列表内容进行关联，控制的对应字母导航内容的选中状态。

   在字母导航列表中，添加点击事件，在点击事件中通过城市列表控制器cityScroller的[scrollToIndex()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll#scrolltoindex)事件，控制城市列表内容的改变，实现二者数据的联动效果。

   ```ts
   Stack({ alignContent: Alignment.End }) {
     List({ scroller: this.cityScroller }) {
       // ...
     }
     // ...
     .onScrollIndex((index: number) => {
       this.selectNavIndex = index - 2;
     })

     Column() {
       List({ scroller: this.navListScroller }) {
         ForEach(this.groupWorldList, (item: string, index: number) => {
           ListItem() {
             Text(item)
               // ...
               .onClick(() => {
                 this.selectNavIndex = index;
                 this.isClickScroll = true;
                 this.cityScroller.scrollToIndex(index + 2, false, ScrollAlign.START);
               })
           }
         }, (item: string) => item)
       }
     }
     // ...
   }
   ```

**实现效果**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/UQlWbFqNRMi7deLTwO_5_g/zh-cn_image_0000002829746521.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=75341DCB6D161CF7CCA2118EE6F5D468B40603D8CAE3F22019FDA0B3058B6AC3)

## 二级联动场景

**场景描述**

通过左边一级列表的选择，联动更新右边二级列表的数据，常用于商品分类选择、编辑风格等二级类别选择页面。

本场景以商品分类列表页面为例，分别通过List组件，对左侧分类导航和右侧导航内容进行展示。在进入页面后，点击左侧分类导航，右侧展示对应导航分类详情列表数据；滑动右侧列表内容，列表标题吸顶展示，左侧对应导航内容则高亮显示。

|页面整体结构图|页面效果图|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/8gN2S9lITnC9qTbbzRaGTA/zh-cn_image_0000002801306664.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9312C7648709D04388C0547DB672D6FF366B05910F1C12FE06F1D7B84F85F90)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/jzmu8OBCSnigo2rRu89hAg/zh-cn_image_0000002801146722.png?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E691A346A96A32E6849E8B8DC8566B36DB85CD3DEFD41FCE7D545B21AC8D5DF)|

**实现原理**

左右各用一个List实现，分别设置其[onScrollIndex()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#onscrollindex)事件，左侧List在回调中判断数据项切换时，调用右侧List滚动到相应类别的对应位置，右侧同理。

**开发步骤**

1. 分别通过List组件构建左侧分类导航数据和右侧分类内容数据。

   ```ts
   List({ scroller: this.navTitleScroller }) {
     ForEach(this.categoryList, (item: NavTitleModel, index: number) => {
       ListItem() {
         Text(item.titleName)
           // ...
       }
     }, (item: NavTitleModel) => JSON.stringify(item.titleName))
   }
   // ...

   List({ scroller: this.goodsListScroller }) {
     ForEach(this.categoryList, (item: NavTitleModel) => {
       ListItemGroup({ space: 12, header: this.goodsHeaderBuilder(item.titleName) }) {
         ForEach(item.goodsList, (goodsItem: GoodsDataModel) => {
           ListItem() {
             Row() {
               Image(goodsItem.imgUrl)
                 // ...
               Column() {
                 Text(goodsItem.goodsName)
                   // ...
                 Text('￥' + goodsItem.price)
                   // ...
               }
               // ...
             }
             // ...
           }
         }, (goodsItem: GoodsDataModel) => JSON.stringify(goodsItem.goodsId))
       }
     }, (item: NavTitleModel) => JSON.stringify(item.goodsList))
   }
   ```

2. 给左侧导航列表添加点击事件，右侧分类详情列表添加[onScrollIndex()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list#onscrollindex)事件，并调用自定义事件listChange方法，在listChange方法内部根据isGoods变量的值，调用对应列表控制器的[scrollToIndex()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-scroll#scrolltoindex)事件，实现导航列表和分类详情数据的联动效果。

   ```ts
   listChange(index: number, isGoods: boolean) {
     if (this.currentTitleId !== index) {
       this.currentTitleId = index;
       if (isGoods) {
         this.goodsListScroller.scrollToIndex(index);
       } else {
         this.navTitleScroller.scrollToIndex(index);
       }
     }
   }
   ```

   ```ts
   List({ scroller: this.navTitleScroller }) {
     ForEach(this.categoryList, (item: NavTitleModel, index: number) => {
       ListItem() {
         Text(item.titleName)
           // ...
           .onClick(() => {
             this.listChange(index, true);
           })
       }
     }, (item: NavTitleModel) => JSON.stringify(item.titleName))
   }
   // ...

   List({ scroller: this.goodsListScroller }) {
     // ...
   }
   // ...
   .onScrollIndex((index: number) => {
     this.listChange(index, false)
   })
   ```

**实现效果**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/xXfWQ1joQmyK_I8WU9-tVQ/zh-cn_image_0000002829706579.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060800Z&HW-CC-Expire=31536000000&HW-CC-Sign=99E93E5B86359D0154FFF4DEC082C68525574B8670329957E281958670E5800F)

## 示例代码

* [基于List组件实现常见列表流场景](https://gitcode.com/harmonyos_samples/CommonListFlows)

