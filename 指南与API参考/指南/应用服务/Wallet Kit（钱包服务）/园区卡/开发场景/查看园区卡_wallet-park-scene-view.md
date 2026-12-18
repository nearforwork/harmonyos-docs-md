# 查看园区卡

查询已开通园区卡的状态并展示，用户可以点击跳转钱包园区卡详情页，查看和使用更多功能。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/mhe-ezFRQWSnCR2x8XtrGQ/zh-cn_image_0000002838525113.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=81448652FF9E12F05697BD98A62EDCFDA1E425769C520128FAE96736A9D71D04)

## 客户端开发

调用[queryPass](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-walletpass#querypass)接口查询园区卡信息。如果已经开通过该卡片，展示"去查看"按钮，点击后调用[viewPass](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-walletpass#viewpass)接口跳转钱包园区卡详情页。

```typescript
async queryPass(): Promise<void> {
   const passStr = JSON.stringify({
      passType: this.passType,
      serialNumber: this.serialNumber
   });
   try {
      const result = await this.walletPassClient.queryPass(passStr);
      const queryPassResult = JSON.parse(result) as QueryPassResult[];
      if (queryPassResult.length > 0 && queryPassResult[0].cardStatus === '0') {
      // 该卡片当前状态已激活，开发者可以展示"去查看"按钮，点击后调用this.viewPass()跳转钱包卡片详情页。
      } else {
      // 无卡片或者卡片状态失效，展示"去开通"按钮，点击后进入卡片开通流程。
      }
   } catch (err) {
      console.error(`Failed to query pass, code:${err.code}, message:${err.message}`);
   }
}

async viewPass(): Promise<void> {
   const passStr = JSON.stringify({
      passType: this.passType,
      serialNumber: this.serialNumber
   });
   try {
      await this.walletPassClient.viewPass(passStr);
   } catch (err) {
      console.error(`Failed to view pass, code:${err.code}, message:${err.message}`);
   }
}
```

