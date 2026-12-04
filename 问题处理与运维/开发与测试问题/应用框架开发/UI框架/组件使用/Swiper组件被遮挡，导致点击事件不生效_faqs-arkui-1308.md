# Swiper组件被遮挡，导致点击事件不生效

## 问题现象

Swiper组件的点击事件不生效，应该如何处理？

问题代码示例参考如下：

```ts
import { PromptAction } from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local message: string = 'Hello World';
  swiperController: SwiperController = new SwiperController();
  imaglist: string[] = [
    'www.example.com',
    'www.example.com',
    'www.example.com',
    'www.example.com'
  ]
  promptAction: PromptAction = this.getUIContext().getPromptAction();
  build() {
    RelativeContainer() {
      Swiper(this.swiperController) {
        ForEach(this.imaglist, (imagurl: string, index: number) => {
          Image(imagurl)
            .width('100%')
            .height(300)
            .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP])
            .onClick(() => {
              this.promptAction.showToast({
                message: '第' + index + '张',
                duration: 1500,
                bottom: "center",
              })
            })
        })
      }
      .id("swiper")
      .clip(false)
      .autoPlay(true)
      .height(280)

      Column() {
        Text(this.message)
          .id('HelloWorld')
          .fontSize($r('app.float.page_text_font_size'))
          .fontWeight(FontWeight.Bold)
          .onClick(() => {
            this.message = 'Welcome';
            this.promptAction.showToast({
              message: '轮播图无法点击\n错误示范',
              duration: 1500,
              bottom: "center",
            })
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .height('100%')
    .width('100%')
  }
}
```

问题效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/4W-hubUsQ2WDPCpV3uZyVA/zh-cn_image_0000002658958241.png?HW-CC-KV=V1&HW-CC-Date=20261204T072916Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E78EE498E2DCF5279494DE64154432A708275DFB62AD7FF1C847C96F6A1AA06 "点击放大")

## 背景知识

* [Swiper](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-swiper)是滑块视图容器，提供子组件滑动轮播显示的能力。
* [点击事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-click)是组件的通用事件。

## 问题定位

* 调试业务代码，确认点击事件是否触发。
* 通过ArkUIInspector查看页面布局是否存在问题（例如组件遮挡）导致点击事件未响应。

## 分析结论

Column组件遮挡Swiper组件，导致Swiper组件无法响应点击事件。

## 修改建议

* **方案一** ：若业务上要求UI界面如此，那么可以参考[如何隔离触摸事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-arkui-1534)（设置hitTestBehavior为HitTestMode.Transparent或HitTestMode.None）来实现Swiper点击事件的响应。

  ```ts
  import { PromptAction } from '@kit.ArkUI';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @ComponentV2
  struct Index {
    message: string = 'Hello World';
    swiperController: SwiperController = new SwiperController();
   // www.example.com仅做示例，需要替换为有效的图片url/resource
    imageList: string[] = [
      'www.example.com',
      'www.example.com',
      'www.example.com'
    ];
    promptAction: PromptAction = this.getUIContext().getPromptAction();

    build() {
      RelativeContainer() {
      // swiper component
        Swiper(this.swiperController) {
          ForEach(this.imageList, (imageUrl: string, index: number) => {
            Image(imageUrl)
              .width('100%')
              .height(300)
              .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP])
              .onClick(() => {
                try {
                  this.promptAction.showToast({
                    message: '第' + index + '张',
                    duration: 1500,
                    bottom: 'center',
                  });
                } catch (error) {
                  let message = (error as BusinessError).message;
                  let code = (error as BusinessError).code;
                  console.error(`showToast args error code is ${code}, message is ${message}`);
                }
              });
          });
        }
        .id('swiper')
        .clip(false)
        .autoPlay(true)
        .height(280);

        Column() {
          Text(this.message)
            .id('HelloWorld')
            .fontSize($r('app.float.page_text_font_size'))
            .fontWeight(FontWeight.Bold)
            .onClick(() => {
              this.message = 'Welcome';
              try {
                this.promptAction.showToast({
                  message: '轮播图无法点击\n错误示范',
                  duration: 1500,
                  bottom: 'center',
                });
              } catch (error) {
                let message = (error as BusinessError).message;
                let code = (error as BusinessError).code;
                console.error(`showToast args error code is ${code}, message is ${message}`);
              }
            });
        }
        .hitTestBehavior(HitTestMode.Transparent)
        .width('100%')
        .height('100%')
        .justifyContent(FlexAlign.Center);
      }
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果预览：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/I42dIuU7Q3qemPOLWTEYHw/zh-cn_image_0000002658838293.png?HW-CC-KV=V1&HW-CC-Date=20261204T072916Z&HW-CC-Expire=31536000000&HW-CC-Sign=DED8D84EE4C1BCB6F5756F4DDDBAE7D23FC3223D8D3D76547EA6C2E7284205D1 "点击放大")
* **方案二** ：调整页面UI布局，使得Swiper组件上方无任何组件遮挡。

  ```ts
  import { PromptAction } from '@kit.ArkUI';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @ComponentV2
  struct Index {
    @Local message: string = 'Hello World';
    swiperController: SwiperController = new SwiperController();
   // www.example.com仅做示例，需要替换为有效的图片url/resource
    imageList: string[] = [
      'www.example.com',
      'www.example.com',
      'www.example.com'
    ];
    promptAction: PromptAction = this.getUIContext().getPromptAction();

    build() {
      RelativeContainer() {
        Swiper(this.swiperController) {
          ForEach(this.imageList, (imageUrl: string, index: number) => {
            Image(imageUrl)
              .width('100%')
              .height(300)
              .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP])
              .onClick(() => {
                try {
                  this.promptAction.showToast({
                    message: `第${index}张`,
                    duration: 1500,
                    bottom: 'center',
                  });
                } catch (error) {
                  let message = (error as BusinessError).message;
                  let code = (error as BusinessError).code;
                  console.error(`showToast args error code is ${code}, message is ${message}`);
                }
              });
          });
        }
        .id('swiper')
        .clip(false)
        .autoPlay(true)
        .height(280);

        Column() {
          Text(this.message)
            .id('HelloWorld')
            .fontSize($r('app.float.page_text_font_size'))
            .fontWeight(FontWeight.Bold)
            .onClick(() => {
              this.message = 'Welcome';
              try {
                this.promptAction.showToast({
                  message: '轮播图无法点击\n错误示范',
                  duration: 1500,
                  bottom: 'center',
                });
              } catch (error) {
                let message = (error as BusinessError).message;
                let code = (error as BusinessError).code;
                console.error(`showToast args error code is ${code}, message is ${message}`);
              }
            });
        }
        .alignRules({
          'top': { 'anchor': 'swiper', 'align': VerticalAlign.Bottom },
          'left': { 'anchor': 'swiper', 'align': HorizontalAlign.Start }
        })
        .width('100%')
        .height('100%')
        .justifyContent(FlexAlign.Center);
      }
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果预览：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/KwKy4nR4Q4yDPlNLIJ6AhA/zh-cn_image_0000002628599024.png?HW-CC-KV=V1&HW-CC-Date=20261204T072916Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A7CB1B00B912F9B12C5195556CC17140705445385C6D2A77D581A50D0E2264F "点击放大")

