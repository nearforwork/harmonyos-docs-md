# 导入小程序资源

开发者可以通过导入小程序的资源，来构建元服务。

1. 在DevEco Studio顶部菜单栏中选择"**Tools** > **ASCF Devtools** > **ASCF Converter**"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/eLTTxOJ3SZ2Eb2Gv9wY7Hg/zh-cn_image_0000002807303120.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=3883F4561E4BA99D974302E2678D0F59FF61ECE9808B52C7F98D129028B21B13)
2. 选择元服务源码目录和输出目录。

   > 注意
   >
   > 在转换之前，请确保ascf目录为空，避免覆盖已有的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/9mKsk0_FRmSxJAax5mIu9w/zh-cn_image_0000002835422851.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=595FC3A1580D2BED422EEA4A09F3844B57C2FBCADA7CC828072903DEE6C7E7EC "单击放大")
3. 配置高级设置。

   可以通过填写对应参数控制转换器行为。当前支持以下参数：
   * --logging=[level]

     用于控制日志最低打印级别，level可取值为["debug" | "info" | "warn" | "error"]，默认级别为"info"。
   * --notaddtodo

     用于控制在转换后的源码中，不支持的接口处不添加注释。建议在压缩后的源码中添加此参数以防止不必要的注释干扰。
4. 适配元服务。

   转换完成后，部分元服务的业务实现方式可能与原小程序存在差异。请参考[开发指南](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/ascf-development-guide)，对相关功能和要求进行适配调整。

