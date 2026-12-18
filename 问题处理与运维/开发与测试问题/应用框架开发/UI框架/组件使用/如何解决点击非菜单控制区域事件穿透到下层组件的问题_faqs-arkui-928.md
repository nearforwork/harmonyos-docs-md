# 如何解决点击非菜单控制区域事件穿透到下层组件的问题

## 问题现象

使用bindContextMenu绑定菜单后，长按弹出菜单时，点击非菜单区域会导致菜单关闭，同时触发下层组件的点击事件（如ListItem的点击事件）。

现象如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/pA4dFCUJR0aJmNgu_uEifw/zh-cn_image_0000002658919533.png?HW-CC-KV=V1&HW-CC-Date=20261218T030518Z&HW-CC-Expire=31536000000&HW-CC-Sign=629999D4B9134C2401D806FE70AC4DB50783D83C9501824C98E53C5B109854E2 "点击放大")

## 背景知识

使用[bindContextMenu](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-menu#bindcontextmenu8)并设置预览图，此时为模态。使用[bindMenu](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-menu#bindmenu)或[bindContextMenu](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-menu#bindcontextmenu8)未设置预览图时，菜单弹出无蒙层，此时为非模态。

## 解决方案

* 方案一：长按触发弹窗的时候，通过设置preview或mask参数将弹窗变成模态弹窗，此时操作不会透传到页面上，但会存在蒙层。

  ```ts
  @Entry
  @Component
  struct Index {
    private scroller = new Scroller();
    private list: string[] = [];


    aboutToAppear(): void {
      for (let i = 0; i < 15; i++) {
        this.list.push(i + '');
      }
    }


    @Builder
    menu() {
      Menu() {
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单1' });
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单2' });
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单3' });
      };
    }


    build() {
      Column() {
        List({ scroller: this.scroller, initialIndex: this.list.length - 1, space: 10 }) {
          ForEach(this.list, (item: string) => {
            ListItem() {
              Row() {
                Text(item);
              }
              .backgroundColor('#F1F3F5')
              .borderRadius(8)
              .justifyContent(FlexAlign.Center)
              .padding(24)
              .width('95%')
              .onClick(() => {
                this.getUIContext().getPromptAction().showToast({ message: item });
              });
            }
            .width('100%')
            .padding(2)
            .bindContextMenu(this.menu(), ResponseType.LongPress, {
              preview: () => {
              },
            });
          });
        }
        .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
        .width('100%')
        .height('100%');
      }
      .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/3WZMf2_rQt6ZaE87KjxAhA/zh-cn_image_0000002628400332.png?HW-CC-KV=V1&HW-CC-Date=20261218T030518Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD15C40F01ECC8BDA53B808CD1BC70169EE637BAC5263E5E2E59B9D0B9E5B5AA "点击放大")

* 方案二：bindContextMenu可以通过绑定一个状态变量来控制菜单的显隐，代码案例如下：

  ```ts
  @Entry
  @Component
  struct Index1 {
    private scroller = new Scroller();
    private list: string[] = [];
    @State flag: boolean[] = new Array(10).fill(false);


    aboutToAppear(): void {
      for (let i = 0; i < 15; i++) {
        this.list.push(i + '');
      }
    }


    @Builder
    menu() {
      Menu() {
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单1' });
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单2' });
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单3' });
      };
    }


    build() {
      Column() {
        List({ scroller: this.scroller, initialIndex: this.list.length - 1, space: 10 }) {
          ForEach(this.list, (item: string, index: number) => {
            ListItem() {
              Row() {
                Text(item);
              }
              .backgroundColor('#F1F3F5')
              .borderRadius(8)
              .justifyContent(FlexAlign.Center)
              .padding(24)
              .width('95%')
              .onClick(() => {
                if (this.flag.some(Boolean)) {
                  return;
                }
                this.getUIContext().getPromptAction().showToast({ message: item });
              });
            }
            .width('100%')
            .padding(2)
           // 长按手势，将控制菜单显隐的值修改为true
            .gesture(LongPressGesture().onAction(event => {
              console.info(`${event}`);
              this.flag[index] = true;
            }))
           // 绑定菜单
            .bindContextMenu(!!this.flag[index], this.menu(), {
              onDisappear: () => {
                this.flag[index] = false;
              }
            });
          });
        }
        .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
        .width('100%')
        .height('100%');
      }
      .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/V47-qKk7TZiJ1bizgFrVpA/zh-cn_image_0000002658799599.png?HW-CC-KV=V1&HW-CC-Date=20261218T030518Z&HW-CC-Expire=31536000000&HW-CC-Sign=B908DB52D721E622B32A3C185A270B206CD8397D65175FBC13781C94974B4870 "点击放大")
* 方案三：popup气泡弹窗默认会带一个透明蒙层，可以使用popup气泡弹窗模拟菜单弹窗。

  ```ts
  @Entry
  @Component
  struct Index2 {
    private scroller = new Scroller();
    private list: string[] = [];
    @State flag: boolean[] = new Array(10).fill(false);


    aboutToAppear(): void {
      for (let i = 0; i < 15; i++) {
        this.list.push(i + '');
      }
    }


    @Builder
    menu(index: number) {
      Menu() {
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单1' })
          .onClick(() => {
            this.flag[index] = false;
          });
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单2' });
        MenuItem({ startIcon: $r('app.media.startIcon'), content: '菜单3' });
      };
    }


    build() {
      Column() {
        List({ scroller: this.scroller, initialIndex: this.list.length - 1, space: 10 }) {
          ForEach(this.list, (item: string, index: number) => {
            ListItem() {
              Row() {
                Text(item);
              }
              .backgroundColor('#F1F3F5')
              .borderRadius(8)
              .justifyContent(FlexAlign.Center)
              .padding(24)
              .width('95%')
              .onClick(() => {
                this.getUIContext().getPromptAction().showToast({ message: item });
              });
            }
            .width('100%')
            .padding(2)
         // 长按手势，将控制菜单显隐的值修改为true
            .gesture(LongPressGesture().onAction(() => {
              this.flag[index] = true;
            }))
         // 通过Popup气泡弹窗来模拟一个菜单
            .bindPopup(!!this.flag[index], {
              enableArrow: false,
              mask: true,// 设置蒙层，默认值为true.也可以设置蒙层颜色
              builder: this.menu(index),
              onWillDismiss: () => {
                this.flag[index] = false;
              }
            });
          });
        }
        .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
        .width('100%')
        .height('100%');
      }
      .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
      .height('100%')
      .width('100%');
    }
  }
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/alOGjJAKT7SsbHZR4VBr2Q/zh-cn_image_0000002628560240.png?HW-CC-KV=V1&HW-CC-Date=20261218T030518Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7B86EA57E287F6CAA5994631F6FC9F403CEF9E5382A858688AA1B8AFDE305D6 "点击放大")

