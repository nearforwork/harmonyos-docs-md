# 项目工程Native版本配置常见问题

**Q：项目工程中怎样配置Native的版本？**

**A**：在工程级build-profile.json5的app.products中如下进行配置：

```json
"products": [
  {
    "name": "default",
    "signingConfig": "default",
    "compatibleSdkVersion": "26.0.0",
    "targetSdkVersion": "26.0.0",
    "runtimeOS": "HarmonyOS",
  }
],
```

