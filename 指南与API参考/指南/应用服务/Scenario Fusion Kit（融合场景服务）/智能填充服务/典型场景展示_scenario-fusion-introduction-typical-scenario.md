# 典型场景展示

如下展示两种智能填充的典型场景。

## 实名购票场景

示例一：智能识别剪贴板内容，一键复制，一键填充。
> 说明
>
> 剪贴板数据源推荐场景目前仅支持中文姓名和中文地址。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/B7ewE9WvTvqtcSxQ7yKkjg/zh-cn_image_0000002829708269.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA34013700702598F3635AFE2B0304DD26AE60E28F9FE9AF18A258E293CC5F8A)

示例二：根据用户输入，智能关联设备上历史表单输入、华为账号等信息提供输入建议，一键填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/XC4e-hidQZS3-bfGJlw_6A/zh-cn_image_0000002829748211.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F96C0F2D0970CEBD25C645D4659967887F6F1FCC6BCDB4693299D0CA54ED6C34)

## 填写收货地址场景

示例一：智能识别剪贴板内容，一键复制，一键填充。
> 说明
>
> 剪贴板数据源推荐场景目前仅支持中文姓名和中文地址。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/OVjmti5QQHa1kqKlM08Chg/zh-cn_image_0000002801308356.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=58063B90FDD581BB300D00345DB20A11BCC7A5F7E17734D87F2A246D24276533)

示例二：根据用户输入，智能关联设备上历史表单输入、华为账号等信息提供输入建议，一键填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/uiXD3DYoSbivWAXxpuPGTA/zh-cn_image_0000002801148416.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C4D2BED96A3329DE773ADB9D25A248676534B4CC9EA2FE0E4F1C2367522A14D)

## 示例代码

```TypeScript
import { autoFillManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct SmartFill {
  @State isClicked: boolean = false;

  build() {
// ...

      Column({ space: 5 }) {
        Row() {
          Text('昵称：').textAlign(TextAlign.End).width('25%')
          TextInput().width('75%').contentType(ContentType.NICKNAME).selectionMenuHidden(true)
        }

        Row() {
          Text('姓名：').textAlign(TextAlign.End).width('25%')
          TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
        }

        Row() {
          Text('手机号码：').textAlign(TextAlign.End).width('25%')
          TextInput().width('75%').contentType(ContentType.PHONE_NUMBER).selectionMenuHidden(true)
        }

        Row() {
          Text('邮箱：').textAlign(TextAlign.End).width('25%')
          TextInput().width('75%').contentType(ContentType.EMAIL_ADDRESS).selectionMenuHidden(true)
        }

        Row() {
          Text('身份证号：').textAlign(TextAlign.End).width('25%')
          TextInput().width('75%').contentType(ContentType.ID_CARD_NUMBER).selectionMenuHidden(true)
        }

        Row() {
          Text('地址：').textAlign(TextAlign.End).width('25%')
          TextInput().width('75%').contentType(ContentType.FORMAT_ADDRESS).selectionMenuHidden(true)
        }

        Button('保存')
          .onClick(() => {
            if (!this.isClicked) {
              // 主动触发保存历史表单输入。
              try {
                autoFillManager.requestAutoSave(this.getUIContext());
              } catch (err) {
                let e: BusinessError = err as BusinessError;
                hilog.error(0x0000, 'DemoTest', 'error: %{public}d %{public}s', e.code, e.message);
              }
              this.isClicked = true;
              // 设置超时时间以防止重复点击按钮保存历史表单输入。
              setTimeout(() => {
                this.isClicked = false;
              }, 1000);
              // 或者通过路由跳转其他页面触发保存历史表单输入。
              this.getUIContext().getRouter().pushUrl({
                url: 'pages/xxxxxx'
              });
            }
          })
          .width('50%')
      }
      .alignItems(HorizontalAlign.Center)
      .height('100%')
      .width('100%')
// ...
  }
}
```

> 说明
>
> * 智能填充在页面发生跳转的时候，或者手动触发保存逻辑的时候，方可触发保存表单逻辑。
>
> * 剪贴板文本内容识别功能现已实现超过90%的准确率。尽管如此，我们认识到在特定场景下仍可能出现识别误差。为了提升填表数据的准确性，我们建议在关键环节引入增强校验。这些校验措施包括但不限于：
>
>   1. 格式校验：自动检测输入格式，确保数据符合预设标准。
>   2. 确认提示：在提交前通过弹窗提示用户再次确认信息，避免输入错误。
> * 若在页面中也提供了弹窗提醒填充建议的功能，为避免弹窗冲突，建议将对应输入组件的[enableAutoFill](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput#enableautofill11)属性设置为"false"以关闭智能填充功能。

