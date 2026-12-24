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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/87W3maJLQ4-G4TTKR3mDgA/zh-cn_image_0000002840745909.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB4C59C1A59CE89B802B4B5A9E0C38B8CD5736B7EE2E74D084809C030AC96D54)
2. 在"推广运营"页签下，点击"产品运营 > 退款管理"，查看用户提交的退款申请，处理退款订单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/Zw-tTH7bQgOPi6xbQO1lkA/zh-cn_image_0000002840625919.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=809A88CADD86BD4F6A86981104ADEF51F16523B76EDBDA44D6E2244E95D8CEE2)
3. 审核或查询退款订单。

   **同意退款**：如果开发者同意退款，可在"退款金额"下输入可退款金额，点击"同意"。在弹窗中点击"确认"，即可完成退款。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/bIVhQ98wQEyNs1aPF8Jk2w/zh-cn_image_0000002812586064.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DFA5EC1A911ADA6931EAE64CE7B10D505D26097C8732AF7326006613D158C57)

   **驳回退款**：开发者不同意退款，可点击"驳回"，输入驳回原因，点击"确认"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/-ABb9GF8QcC-V5b2hcsZPQ/zh-cn_image_0000002812746068.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=2729FC462CEFB21766718656A82904F351DFEEBE68A2738B21024530FF74413A)

   **退款详情页面审核退款**：开发者也可以在退款详情页面审核退款，输入退款金额后选择"同意"或"驳回"，点击提交，完成审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/xwlGfP2JSkiDb8rduegxWg/zh-cn_image_0000002840745911.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A25FFFECA4052AA9614C41A0FC0B5963B80627E531BADBC894D27C66881C84)

   **查询退款订单**：点击"已完成"页签，开发者可以按退款单的"申请时间"由新到旧或者由旧到新的排序，展示已处理的退款单。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/KSWFHyzUSbm0zsnQ8NeFPQ/zh-cn_image_0000002840625921.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCBFA7D7D1F3C9BC430CD70BE70A4ABBFCDDCA0F4171DF26A75ECC92A128DD28)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/md1NzlYAQLaulg0R3ccVJA/zh-cn_image_0000002812586066.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AF556066EEB8E446758E5FEE63C3AE7EA457597CA93B21BF8C447DA10A0A7BE)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/JvDEKVrqTM69uYuQjFJDgg/zh-cn_image_0000002812746070.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=60426850E14C8F48980D95BDF1169F6239B81AF2AE9D209222544D917BCC798A)
2. 在"对订单有疑问"页面，点击"申请退款"，选择退款原因后，提交退款申请，提交后等待应用审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/cXn9x72jTIaGIQT7swMg8w/zh-cn_image_0000002840745913.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=C86BB28CE49FE31F0B5D590A18E14CFB349547E92B2FCBD2A9BB65531B83F3AC)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/3lVQBFkuTHyk7SZDIUQPzw/zh-cn_image_0000002840625923.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=9451D4E46C610E978DD84D7E0ABBDA53A74993AAA90B237E0D4B0AE654B2ACFF)

   用户提交退款后，可点击"查看退款记录"，在"退款记录"查看所有退款订单的退款状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/fhjrTAfiQkq6fm2of84xhA/zh-cn_image_0000002812586068.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=4156D1FBD7B21E0F33135646B9563A1E65DD0FC3EAB4CCCC274D10DE3CDBE516)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/L1VjBVBUSlerjThtfRwk-w/zh-cn_image_0000002812746072.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=F74FE0725AF72A7D6D7AB78201E594CB63DC9458CACFA329454C28488B5B48CC)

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

