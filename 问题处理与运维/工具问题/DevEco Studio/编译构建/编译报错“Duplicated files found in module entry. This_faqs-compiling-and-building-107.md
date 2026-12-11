# 编译报错"Duplicated files found in module entry. This may cause unexpected errors at runtime"

**问题现象**

编译构建时，报错"Duplicated files found in module entry. This may cause unexpected errors at runtime"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/arNWtS-vS3Gjy1f6FdK8yA/zh-cn_image_0000002654837855.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE7C5866DD06B1F1E24FA90FEEF3E78FAB0BA06856A1F772EF07CC0D2F9A3BBF "点击放大")

**解决措施**

该报错是从不同的包中收集到了相同名称的so包，导致so包冲突，可在模块级build-profile.json5文件中添加enableOverride字段并设置true。更多内容可参考[模块级build-profile.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile)。

```json
"buildOption": {
  "nativeLib": {
    "filter": {
      "enableOverride": true
    }
  }
},
```

