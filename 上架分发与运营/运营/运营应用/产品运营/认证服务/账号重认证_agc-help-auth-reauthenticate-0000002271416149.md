# 账号重认证

## 前提条件

* 您需要在HarmonyOS 开发者中心[开通认证服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-enable-service-0000002271422405)。
* 您需要先在您的应用中[集成SDK](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-integration-sdk-0000002236337006)。

## 开发步骤

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/qriW5aN8SoO3K8FBc30X3g/zh-cn_image_0000002748609629.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=45375A1A2178A636A4C2C2CC26E2A3B7C13A5E8E19D9BC58E10463A7F24E7795 "点击放大")

对于销户、修改密码、关联账号以及重置手机账号和邮箱账号这些敏感操作，要求用户必须在5分钟内登录过应用才能执行。如果您执行敏感操作时已经登录超过5分钟，该操作会抛出AGCAuthError异常，并收到错误码为203818081的错误，这种情况下您可以先调用[AuthUser.userReauthenticate](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-api-authuser-0000002273781645#section49111416135613)，重认证账号后再执行敏感操作。

```typescript
import auth from '@hw-agconnect/auth';

auth.getCurrentUser().then(user => {
  if (!user) {
    return;
  }
  user.userReauthenticate({
    credentialInfo: {
      kind: 'phone',
      password: 'your password',
      phoneNumber: '138********',
      countryCode: '86',
      verifyCode: 'xxxxxx'
    }
  });
});
```

