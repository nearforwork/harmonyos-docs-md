# 如何解决编译报错"Indexed access is not supported for fields(arkts-no-props-by-index)"的问题

**问题现象**

动态调用类或接口的字段会导致编译报错：Indexed access is not supported for fields (arkts-no-props-by-index)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/nvl_5aglQgKX8NSI2CQ_5A/zh-cn_image_0000002654837917.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=271E39FDF69BFFBF566D16DE83D0787F4543658A629388E633103832A1536972)

**解决方案**

修改代码：

```typescript
getValue(breakpoint: string): T {
  return Reflect.get(this.options, breakpoint) as T;
}
```

