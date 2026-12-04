# 如何获取BuildProfile中的值

生成 BuildProfile 文件后，可以通过相对路径在代码中引入该文件。例如，在 HAR 模块的 Index.ets 文件中使用该文件：

```typescript
import BuildProfile from './BuildProfile';
```

获取 BuildProfile 类中的值：

```typescript
const HAR_VERSION: string = BuildProfile.HAR_VERSION;
const BUILD_MODE_NAME: string = BuildProfile.BUILD_MODE_NAME;
const DEBUG: boolean = BuildProfile.DEBUG;
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/b-ZFAEY3QJqWCh8GwXUJSg/zh-cn_image_0000002654837847.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A7607E59D36F6F0B690C08FAC4241257CC81A6CDCAABD7D4B807B815F488ACC "点击放大")

**参考链接**

[HAR运行时获取编译构建参数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-get-build-profile-para-guide#section68146594553)

