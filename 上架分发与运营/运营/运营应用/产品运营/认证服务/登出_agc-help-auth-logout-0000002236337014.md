# 登出

## 前提条件

* 您需要在HarmonyOS 开发者中心[开通认证服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-enable-service-0000002271422405)。
* 您需要先在您的应用中[集成SDK](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-integration-sdk-0000002236337006)。

## 开发步骤

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/dPP-3G2GRqCLt1wyJ8YAlA/zh-cn_image_0000002748610399.png?HW-CC-KV=V1&HW-CC-Date=20261105T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=40B1F0087AC6C8FC4030EB32A8D6F8B952F6C4FB88ACAE503646830EA345A556 "点击放大")

当用户不再使用应用，或者需要使用其他账号登录时，需要调用[Auth.signOut](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-api-auth-0000002273777093#section4122193119119)登出当前用户。用户一旦被登出，端侧的用户信息和Token将被清除。

```typescript
import auth from '@hw-agconnect/auth';
import { BusinessError } from '@kit.BasicServicesKit';

auth.signOut().then(() => {
  // 登出成功
}).catch((error: BusinessError) => {
  // 登出失败
});
```

