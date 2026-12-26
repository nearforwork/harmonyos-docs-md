# 开票

## 用户申请开发票

从6.1.0(23)版本开始，支持开发票功能。若用户购买应用内数字商品后需要申请开发票，可选择需要申请开票的订单后根据页面指引，提交开发票信息。

用户可按照以下步骤：

1. 选择"手机设置 > 华为账号 > 付款与账单 > 发票中心"，点击"开发票"，在需要开发票的订单后，点击"下一步"，进入"开发票"页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/B77ezYvMQjOnYVtCETvAgw/zh-cn_image_0000002815579050.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6421FEE8BBB39270581CA656B32A1A2A81D63E26DE451D89C1D1E14CBADB66B)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/N94SYq10RSmAEwM2mJLchA/zh-cn_image_0000002843858793.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0AAF7674E8135C9F0DFE048B481A18CAABF8F2C90DD700D4B7334C96DEDD6E0)
2. 在"开发票"页面，选择发票类型、抬头类型，输入发票抬头、税号和电子邮箱，然后提交开发票申请，提交后等待即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/lLFq6JnaRzWuk2afVSpLYA/zh-cn_image_0000002843778813.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=B851F0B1FEE73863469E2D441F4D02855A0C85C3645D4F483F1617762005F768)

   用户提交开发票申请后，返回"发票中心"页面，在"我的发票"中查看所有订单的开发票状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/OqxMPI5ZQBWTygC7cRukGA/zh-cn_image_0000002815739022.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=18494BCDAC205AE0B6B2A062BE4B3A608B64D9823D7827E4ADFADAAB319D4964)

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

