# 如何实现Flex组件的宽高自适应子组件

## 问题现象

问题1：Flex方向为Column时，默认高度会撑满Flex的父容器。如何让Flex的高度自适应子组件的高度？

问题2：Flex方向为Row时，默认宽度会撑满Flex的父容器，如何让Flex宽度自适应子组件的宽度？

问题1效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/-kq87c8HSbyKAFPkLRnh1Q/zh-cn_image_0000002658845079.png?HW-CC-KV=V1&HW-CC-Date=20261218T030514Z&HW-CC-Expire=31536000000&HW-CC-Sign=83ACDB779974DC8F9E7FAF36BFBDC7EBBF6AFC9ED02FE89DCA34A7B601B7B32F "点击放大")

问题2效果预览：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/Bdd0mNkQROuj6MqP93CUVw/zh-cn_image_0000002628765708.png?HW-CC-KV=V1&HW-CC-Date=20261218T030514Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D077D69884C5FA8F4580177610AF496E3D728A8D56EB65630153E612C04ABD4 "点击放大")

## 背景知识

* [Flex](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex)是以弹性方式布局子组件的容器组件，提供更加有效的方式对容器内的子元素进行排列、对齐和分配剩余空间。
* Flex主轴不设置长度时默认撑满父容器。主轴长度可设置为auto使Flex自适应子组件布局，自适应时，Flex长度受[constraintSize](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size#constraintsize)属性以及父容器传递的最大最小长度限制，且constraintSize属性优先级更高。
* [组件区域变化事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-area-change-event)，组件显示的尺寸、位置等发生变化时触发[onAreaChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-area-change-event#onareachange)，仅会响应由布局变化所导致的组件大小、位置发生变化时的回调，可以获取组件位置和尺寸信息。
* [组件尺寸变化事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-size-change-event)，组件显示的尺寸发生变化时触发[onSizeChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-size-change-event#onsizechange)，仅会响应由布局变化所导致的组件尺寸发生变化时的回调，可以获取组件尺寸信息。

## 解决方案

* **方案一** ：参考背景知识，Flex组件主轴方向设置长度为auto时，Flex自适应子组件布局。

  问题1：Flex方向为Column，可以将Flex组件高度设置为auto，使Flex自适应子组件布局的高度。

  ```ts
  @Entry
  @Component
  struct FlexExample1 {
    build() {
      Column({ space: 10 }) {
        Text('Flex方向为Column');
        Flex({ direction: FlexDirection.Column }) {
          Text('Flex的子组件\nHello World!')
            .backgroundColor('#330a59f7')
            .textAlign(TextAlign.Center)
            .borderRadius(30)
            .padding(20);
        }
        .backgroundColor('#f1f3f5')
        .height('auto');
      }
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果预览：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/H8VpZFikShS3YaPJKvgCXg/zh-cn_image_0000002658965033.png?HW-CC-KV=V1&HW-CC-Date=20261218T030514Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC3C48AE2C26D579F1BC5FAACDBD93D5BA89D3CEC03274B8A7D5502BF297FC03 "点击放大")

  问题2：Flex方向为Row时同理，设置宽度为auto，使Flex自适应子组件布局的宽度。

  ```ts
  @Entry
  @Component
  struct FlexExample2 {
    build() {
      Column({ space: 10 }) {
        Text('Flex方向为Row');
        Flex({ direction: FlexDirection.Row }) {
          Text('Flex的子组件\nHello World!')
            .backgroundColor('#330a59f7')
            .textAlign(TextAlign.Center)
            .borderRadius(30)
            .padding(20);
        }
        .backgroundColor('#f1f3f5')
        .width('auto');
      }
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果预览：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/qTskJD9iSmm6DjVTRQcpVA/zh-cn_image_0000002628605828.png?HW-CC-KV=V1&HW-CC-Date=20261218T030514Z&HW-CC-Expire=31536000000&HW-CC-Sign=CED6DC2746F1026C0E55328679DE87C022905F7608B80F71B592267C73F90E05 "点击放大")
* **方案二** ：Flex主轴方向长度默认设置'100%'，子组件布局完成时通过onSizeChange/onAreaChange获取尺寸信息，根据子组件尺寸设置Flex主轴方向长度。

  问题1：Flex方向为Column时，通过onSizeChange获取子组件高度，设置Flex高度。

  ```ts
  @Entry
  @Component
  struct FlexExample3 {
    @State flexHeight: number | string = '100%'; // 默认情况主轴占满

    build() {
      Column({ space: 10 }) {
        Text('Flex方向为Column');
        Flex({ direction: FlexDirection.Column }) {
          Text('Flex的子组件\nHello World!')
            .backgroundColor('#330a59f7')
            .textAlign(TextAlign.Center)
            .borderRadius(30)
            .padding(20)
            .onSizeChange((oldSize, newSize) => { // 也可以使用onAreaChange
              this.flexHeight = newSize.height as number; // 获取子组件高
            });
        }
        .backgroundColor('#f1f3f5')
        .height(this.flexHeight);
      }
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果预览：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/1zCagtmzSKC7Cphtz5il2A/zh-cn_image_0000002658845081.png?HW-CC-KV=V1&HW-CC-Date=20261218T030514Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0DCE069B151A689467C246694ACCA6F54D50F69E4D0DA8474351F275C10DFD3 "点击放大")

  问题2：Flex方向为Row时，通过onSizeChange获取子组件宽度，设置Flex宽度。

  ```ts
  @Entry
  @Component
  struct FlexExample4 {
    @State flexWidth: number | string = '100%';// 默认情况主轴占满

    build() {
      Column({ space: 10 }) {
        Text('Flex方向为Row');
        Flex({ direction: FlexDirection.Row }) {
          Text('Flex的子组件\nHello World!')
            .backgroundColor('#330a59f7')
            .textAlign(TextAlign.Center)
            .borderRadius(30)
            .padding(20)
            .onSizeChange((oldSize, newSize) => { // 也可以使用onAreaChange
              this.flexWidth = newSize.width as number;// 获取子组件宽
            });
        }
        .backgroundColor('#f1f3f5')
        .width(this.flexWidth);
      }
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果预览：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/LFYm7BQyThG8RKy1L5iPZg/zh-cn_image_0000002628765710.png?HW-CC-KV=V1&HW-CC-Date=20261218T030514Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBAAEB8F32579491E2D6774B9E7CC92B8BFF773F0D6E226085D8B71D133AE66C "点击放大")

