# 如何判断应用是release包还是debug包

## 问题现象

如何判断应用是否为release包？

## 解决方案

* 方法1：通过命令行：
  * bm dump -n [bundleName] |grep appProvisionType：判断应用程序签名证书文件的类型来判断release还是debug。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/i77uTEZ1TLaruZsOCgR6PA/zh-cn_image_0000002628791476.png?HW-CC-KV=V1&HW-CC-Date=20261204T072910Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F520AC4AF1277642B858C35C36F7595461757E3DA791B8EC87D22681B1C59C8 "点击放大")

  * bm dump -n [bundleName] |grep debug：标识应用是否处于调试模式，取值为true表示应用处于调试模式，取值为false表示应用处于非调试模式，以及应用程序签名证书文件的类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/Ser697PFRu6xODpjCyhu1w/zh-cn_image_0000002658990791.png?HW-CC-KV=V1&HW-CC-Date=20261204T072910Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEEAA69A6B75B50E5C0410DD742D203990ABCE153CC266FF9F41C7C44005373E)

* 方法2：通过bundleManager.getBundleInfoForSelf获取自身的应用程序信息：
  * [ApplicationInfo.appProvisionType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-bundlemanager-applicationinfo)表示应用程序签名证书文件的类型，分为debug和release两种类型。示例代码如下：

    ```ts
    import { bundleManager } from '@kit.AbilityKit';
    import { BusinessError } from '@kit.BasicServicesKit';

    @Entry
    @Component
    struct Index {

      build() {
        RelativeContainer() {
          Text('查询应用程序信息')
            .id('HelloWorld')
            .fontSize('25vp')
            .fontWeight(FontWeight.Bold)
            .alignRules({
              center: { anchor: '__container__', align: VerticalAlign.Center },
              middle: { anchor: '__container__', align: HorizontalAlign.Center }
            })
            .onClick(() => {
              let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION;
              bundleManager.getBundleInfoForSelf(bundleFlags).then((data) => {
                let appProvisionType = data.appInfo.appProvisionType;
                console.info(`应用签名证书类型: ${appProvisionType}`);
              }).catch((err: BusinessError) => {
                console.info(`code: ${err.code}; message: ${err.message}`);
              });
            })
        }
        .height('100%')
        .width('100%')
      }
    }
    ```

* 方法三：在编译构建时，Hvigor会生成BuildProfile类，可以通过该类在运行时获取编译构建参数，BuildProfile.BUILD_MODE_NAME即为编译模式。参考链接：[获取自定义编译参数-能力说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-get-build-profile-para-guide)。

