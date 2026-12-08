# 退款

当[用户申请退款](#用户申请退款)时，对于非游戏类应用，开发者可以在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)上审核退款订单，实现用户的退款。
> 说明
>
> * 退款只能由用户发起，具体参见[用户申请退款](#用户申请退款)。
>
> * 对于游戏类应用，[用户申请退款](#用户申请退款)后，由华为游戏运营人员审核退款，开发者可跳过此章节。

## 开发者审核退款订单

开发者使用退款管理功能，需要拥有至少一个具备退款权限的角色：账号持有者、管理员、App管理员、财务。具体可查看[添加成员账号](https://developer.huawei.com/consumer/cn/doc/app/team-account-guide-0000002735960448#section1674403322314)。

添加完账号后，开发者可按照以下步骤审核用户的退款订单：

1. 开发者登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击"应用管理"，在左上角应用卡片处选择待处理退款订单的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/PGHsNHWpQCiqqFNyGnlFNQ/zh-cn_image_0000002801148178.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=415D087EE0F6B7BD1F29769A79DCD352FE140DDA96E3E9F165E36EE4E059A8E3)
2. 在"推广运营"页签下，点击"产品运营 > 退款管理"，查看用户提交的退款申请，处理退款订单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/DqMrw6MgSmedPzledH6xCg/zh-cn_image_0000002829708031.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4424B7C136F33A5CCE82003F42997CD3E2FCA1282B8FEC2EA583E0178DFFF51)
3. 审核或查询退款订单。

   **同意退款**：如果开发者同意退款，可在"退款金额"下输入可退款金额，点击"同意"。在弹窗中点击"确认"，即可完成退款。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/xZM11m-jSHO8kcxglcefjQ/zh-cn_image_0000002829747975.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DE35CE6D1E06608B2AE22FF9779D6E488F72828E43C3803BFE1E130C732498C)

   **驳回退款**：开发者不同意退款，可点击"驳回"，输入驳回原因，点击"确认"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/XYcYECLxQU61WLf6VYnL-g/zh-cn_image_0000002801308120.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4EF87A339AFECC8E95A5C894C6B2F68B89403B68415B8C5CD591E435197BABF)

   **退款详情页面审核退款**：开发者也可以在退款详情页面审核退款，输入退款金额后选择"同意"或"驳回"，点击提交，完成审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/wxwfqxkKTs6L802B6WQGVA/zh-cn_image_0000002801148180.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6B4B8B1B2BAB58E31606C3D0D9AAB91445F4206E7E2B6E33890F094D4DFE501)

   **查询退款订单**：点击"已完成"页签，开发者可以按退款单的"申请时间"由新到旧或者由旧到新的排序，展示已处理的退款单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/JFEpqMlGTym4feFftVKY9g/zh-cn_image_0000002829708033.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E22ABBDDA03C63C0876A656B42FEEF1D065B800DAAB1F78A95CDCF4FA807B92)

   退款订单状态如下：

   |**序号**|**退款订单状态**|**说明**|
   |:-----|:---------|:------------------------------|
   |1|申请已拒绝|开发者驳回退款订单。|
   |2|申请已通过|开发者同意退款订单。|
   |3|退款成功|开发者同意退款，且华为操作退款成功。|
   |4|退款失败|开发者同意退款，且华为操作退款失败。|
   |5|超期未处理|开发者未按规定时间处理退款订单时，退款订单由华为运营进行审核。|

## 用户申请退款

> 说明
>
> * 生态应用订单退款最低系统版本要求为6.16.10（检查版本可参考以下路径"系统设置-华为账号-付款与账单-更多设置-关于"）。
>
> * 退款申请后到退款完成非实时，一般从发起申请退款到完成需要7个工作日左右。

若用户购买应用内数字商品后需要申请退款，可选择某笔订单后根据页面指引，提交退款信息。开发者审核完成后，用户可收到退款金额。

用户可按照以下步骤申请订单退款：

1. 在"手机设置 > 华为账号 > 付款与账单 > 购买记录"中点击待退款的订单，跳转至详情页面，点击"对订单有疑问"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/X9JcHxfVRbGEU88LD1ye8Q/zh-cn_image_0000002829747977.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B49290FF3A50F1EF456931C2201186CA436AC81AC9F2C984EF7D752681517E9)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/mJqVkNpqQw-J4H10sraFPQ/zh-cn_image_0000002801308122.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=252069D7A14C0EF74D49EACF35A0273F255F75B9FE0273C12BBB467E21ECAB47)
2. 在"对订单有疑问"页面，点击"申请退款"，选择退款原因后，提交退款申请，提交后等待应用审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/CnkSamSCQJOgb7QUhIX86Q/zh-cn_image_0000002801148182.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0733F7819065E83F353A276F2B17EA0B6D39C5BC9733A1B74222C488F016147A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/cbXTVUXRS6mwRReo_VOpZw/zh-cn_image_0000002829708035.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=74B1D98249325ED2FEA5149EBB11685F54CAD8969AF876FD4A75B595C9BFECA8)

   用户提交退款后，可点击"查看退款记录"，在"退款记录"查看所有退款订单的退款状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/jTwTxAZaTLaj5Th9nkMMHg/zh-cn_image_0000002829747979.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=78845F427290356EE30B1E84D36D68FFF416052E575221684E8E2D669193F045)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/m_pYSE7aRgeXT2T9uyj4fw/zh-cn_image_0000002801308124.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=806629398F75CB1244F20E5ECB779446C0546D0F792B993B2B96287EDE68314A)

## 应用内接入退款入口

> 说明
>
> * 仅支持非游戏类应用接入。
>
> * 该退款入口仅支持应用本身所产生的订单的退款。

**拉起退款**

用户发起退款后，应用客户端向IAP Kit发送[createRefundRequest](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-iap#iapcreaterefundrequest)请求拉起退款页面，请求中需携带待退款的订单号（purchaseOrderId）。

**代码示例**

```TypeScript
import { iap } from '@kit.IAPKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import Logger from '../common/Logger';
// ...
  /**
   * 拉起退款界面
   */
  async createRefundRequest() {
    if (!this.purchaseOrderId) {
      Logger.error(TAG, `Failed to create refund request. Error params`);
      return;
    }
    const context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
    await iap.createRefundRequest(context, this.purchaseOrderId).then(() => {
      // 退款成功
      Logger.info(TAG, 'Succeeded in create refund request.');
      // ...
    }).catch((err: BusinessError) => {
      // 退款失败
      Logger.error(TAG, `Failed to create refund request. Code is ${err.code}, message is ${err.message}`);
      // ...
    });
  }
```

