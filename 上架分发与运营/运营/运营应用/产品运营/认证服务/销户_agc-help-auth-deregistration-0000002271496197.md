# 销户

## 前提条件

* 您需要在HarmonyOS 开发者中心[开通认证服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-enable-service-0000002271422405)。
* 您需要先在您的应用中[集成SDK](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-integration-sdk-0000002236337006)。

## 开发步骤

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/g_qpGUTORg2kKRrIBeQMBg/zh-cn_image_0000002718929328.png?HW-CC-KV=V1&HW-CC-Date=20261105T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=E34AEB6110DBBD67EEC0E5C4D9BB8A70596D46E3D5B56B79AC75EEC419BE3355 "点击放大")

当用户不再使用应用，可以注销当前用户。您需要调用[Auth.deleteUser](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-api-auth-0000002273777093#section197703751114)实现该功能，用户一旦被注销，将会在删除服务端侧用户信息的同时，清空客户端侧用户信息和Token。

```typescript
import auth from '@hw-agconnect/auth';

auth.deleteUser();
```

> 说明
>
> 对于销户操作，要求用户必须在5分钟内登录过应用才能执行。若登录已超时，请参见[账号重认证](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-reauthenticate-0000002271416149)先完成重认证。

