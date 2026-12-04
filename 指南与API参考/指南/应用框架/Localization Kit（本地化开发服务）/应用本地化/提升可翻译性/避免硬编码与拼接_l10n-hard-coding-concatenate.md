# 避免硬编码与拼接

## 使用场景

本地化的关键操作是资源文件的翻译，为提升翻译可行性在开发过程中应避免硬编码与拼接。

例如，下图中将"Rain tomorrow"和"Bring an umbrella"两句直接拼接在一起，造成语句大小写问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/XNKb9i0hSmeFKm48HvJWHQ/zh-cn_image_0000002826511937.png?HW-CC-KV=V1&HW-CC-Date=20261130T072736Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FE423FD63FFC3CCAE83567802F939C45F79F4E419D1ACE7C40D25D649BD5AE4)

## 约束与限制

1. 避免使用硬编码，将需要翻译的字符串提取到资源文件中，与代码分离，然后使用相关的接口加载，具体请参考[提供多语言资源](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/l10n-multilingual-resources)。

2. 避免字符串直接拼接，若语句存在变化部分（如"打开视频"和"打开浏览器"，变化部分是"视频"和"浏览器"），对应变量应使用占位标识，呈现完整的语句表达。

   资源占位符示例：

   ```ts
   {
     "name": "string1",
     "value": "打开%s"
   }
   ```

