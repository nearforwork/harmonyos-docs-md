# 开票

## 用户申请开发票

从6.1.0(23)版本开始，支持开发票功能。若用户购买应用内数字商品后需要申请开发票，可选择需要申请开票的订单后根据页面指引，提交开发票信息。

用户可按照以下步骤：

1. 选择"手机设置 > 华为账号 > 付款与账单 > 发票中心"，点击"开发票"，在需要开发票的订单后，点击"下一步"，进入"开发票"页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/wMAe2DtqRMCIiXliSK5LHg/zh-cn_image_0000002838484851.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=1261A1C1BF82C629280EDB948DB69D58951E59390624785D9905244E77516930)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/rgfKJBKYQlKo8KrlDXpR0Q/zh-cn_image_0000002810364924.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=E56FBE2EDB8E585FE2D1302BA2E8E4C1DCB262FC324E875584932F50519580EF)
2. 在"开发票"页面，选择发票类型、抬头类型，输入发票抬头、税号和电子邮箱，然后提交开发票申请，提交后等待即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/w6Mu18vAT5WSfxX55Vf29g/zh-cn_image_0000002838524823.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=449419700C6021AC60C6827A89F0252BD64913232C5F8F9097317DD09AD0D679)

   用户提交开发票申请后，返回"发票中心"页面，在"我的发票"中查看所有订单的开发票状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/pgQMbn-DRCOz0gb1IR4dFg/zh-cn_image_0000002810524920.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D59167B3B5760E0F60DD0C34EB4FBB910342FE6039806A8F5E96452B24D50C1)

## 应用内接入开发票入口

**拉起开发票页面**

用户发起申请开发票后，应用客户端向IAP Kit发送[showManagedInvoices](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-iap#iapshowmanagedinvoices)请求拉起开发票页面，请求中需携带待开发票的订单号（purchaseOrderId）。

**代码示例**

```TypeScript
import { iap } from '@kit.IAPKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import Logger from '../common/Logger';
// ...
  /**
   * 拉起开发票界面
   */
  async showManagedInvoices() {
    if (!this.purchaseOrderId) {
      Logger.error(TAG, `Failed to show invoice page. Error params`);
      return;
    }
    const context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
    await iap.showManagedInvoices(context, this.purchaseOrderId).then(() => {
      // 请求成功
      Logger.info(TAG, 'Succeeded in showing invoice page.');
      // ...
    }).catch((err: BusinessError) => {
      // 请求失败
      Logger.error(TAG, `Failed to show invoice page. Code is ${err.code}, message is ${err.message}`);
      // ...
    });
  }
```

