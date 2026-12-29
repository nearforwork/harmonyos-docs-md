# 三方平台开发

三方平台支持ASCF元服务，详情请参考[HarmonyOS开发服务商开发指南](https://developer.huawei.com/consumer/cn/doc/SPPartnerCenter-develop-Guides/sp_partner-hmos_develop_develop_guide-0000002102828869)接入。

开发者可以在AppScope/ext.json中配置所需的信息，三方平台会替换、自动替换后打包为不同的参数，并且会将ext对象生成ascf/ascf_src/extConfig.json。配置信息详情请参考[extJson说明](https://developer.huawei.com/consumer/cn/doc/SPPartnerCenter-develop-Guides/extjson-description-0000002554249601)

ASCF框架[API-三方平台](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/apis-third-party-platform)提供了 has.getExtConfigSync 或者 has.getExtConfig 获取到这些配置信息。

```js
has.getExtConfig({
  success: (res) => {
    console.info('getExtConfig success', res);
  },
  fail: (err) => {
    console.error('getExtConfig fail', err);
  },
  complete: (res) => {
    console.info('getExtConfig complete', res);
  }
})
```

