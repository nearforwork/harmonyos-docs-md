# ArkUI平板分栏显示异常问题定位

## 问题现象

平板开启强制横屏选择分栏视图，应用内页面分栏显示异常。

## 定位过程

使用UIView查看页面组件布局，发现当前页面未采用Navigation组件实现路由控制。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/j4GmKGhUShin_idiIk1Weg/zh-cn_image_0000002771832192.png?HW-CC-KV=V1&HW-CC-Date=20261204T072918Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F2A3CBE822FADB7D9A642486B5A7451EC8E382767C66BA5B9711898C73A75E2 "点击放大")

## 分析结论

HarmonyOS系统分栏功能为Navigation组件的特性，该应用此处页面未采用Navigation组件做路由控制，故也未适配分栏模式，当使用系统强制横屏功能，打开分栏模式会导致页面显示异常。

## 修改建议

应用代码中采用Navigation组件做路由控制，实现页面间跳转，并根据业务需要合理设置Navigation组件的mode属性，如果需要分栏，该属性参数就配置成NavigationMode.Split，代码样例如下所示。

```ts
import { ComponentContent } from '@kit.ArkUI';

@Builder
function PlaceholderPage() {
  Column() {
    Text("分栏模式占位页")
      .fontSize(22)
      .fontWeight(500)
      .margin({ top: 200 });
  }.width("100%")
  .height("100%");
}

@Entry
@Component
struct NavigationExampleDemo {
  private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
  placeholder = new ComponentContent(this.getUIContext(), wrapBuilder(PlaceholderPage));

  @Builder
  NavigationTitle() {
    Column() {
      Text('Title')
        .fontColor('#182431')
        .fontSize(20)
        .lineHeight(30)
        .fontWeight(500);
      Text('subtitle')
        .fontColor('#182431')
        .fontSize(14)
        .lineHeight(19)
        .opacity(0.4)
        .margin({ top: 2, bottom: 20 });
    }.alignItems(HorizontalAlign.Start);
  }

  build() {
    Column() {
      Navigation() {
        TextInput({ placeholder: 'search...' })
          .width('90%')
          .height(40)
          .backgroundColor('#F1F3F5')
          .margin({ top: 8 });

        List({ space: 12, initialIndex: 0 }) {
          ForEach(this.arr, (item: number) => {
            ListItem() {
              Text('' + item)
                .width('90%')
                .height(72)
                .backgroundColor('#F1F3F5')
                .borderRadius(24)
                .fontSize(16)
                .fontWeight(500)
                .textAlign(TextAlign.Center);
            };
          }, (item: number) => item.toString());
        }
        .height(324)
        .width('100%')
        .margin({ top: 12, left: '10%' });
      }
      .title(this.NavigationTitle)
      .titleMode(NavigationTitleMode.Full)
      .toolbarConfiguration([
        {
         // $r("app.media.startIcon")需要替换为开发者所需的图像资源文件
          value: '首页',
          icon: $r("app.media.startIcon")
        },
        {
          value: '菜单',
          icon: $r("app.media.startIcon")
        },
        {
          value: '我的',
          icon: $r("app.media.startIcon")
        }
      ], { backgroundColor: '#FFFFFF' })
      .mode(NavigationMode.Split)
      .hideTitleBar(false)
      .hideToolBar(false)
      .splitPlaceholder(this.placeholder);
    }.width('100%').height('100%');
  }
}
```

