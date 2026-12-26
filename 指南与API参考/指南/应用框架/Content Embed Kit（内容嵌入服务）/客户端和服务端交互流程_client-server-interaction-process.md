# 客户端和服务端交互流程

[OE](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#object-editor-oe对象编辑)框架采用ExtensionAbility机制进行扩展，主要架构元素包括：[OE Extension](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#oe-extensionoe扩展)和[OE SA](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#oe-saoe系统服务)。外部依赖元素包括：[AMS](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#ability-manager-service-amsability管理服务)和[BMS](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#bundle-manager-service-bms包管理服务)。

以下是OE客户端和服务端交互流程：客户端依赖服务端的OE Extension执行文档的嵌入与编辑操作；服务端则负责OE Extension的统一注册与管理。在运行时，服务端依据客户端请求，**动态启动**相应的OE Extension实例，以响应文档处理需求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/E_i1DKwTS1OBj_tNaoAkRQ/zh-cn_image_0000002843777941.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2C0D6F781722285F70C04124AB8427124B1EB189604C28B5E166C685632CA87)

下图为应用间内容嵌入与协同编辑开发时序图。

客户端和服务端开发步骤详见：[客户端应用开发](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-client-guidelines)和[服务端应用开发](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-server-guidelines)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/oDa-MsbDQvakFvlUfWpb8Q/zh-cn_image_0000002815738152.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101710Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6DFC1631C480CAB0AAC2BE96AEB73DADE47B069070E1D6218F20D2FDE598FF8)

1. 创建[OE文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#oe-documentoe文档)：客户端创建OE文档有三种方式：基于[OEID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#oeidoe文档标识符)创建OE文档，基于文件创建OE文档，基于[OE格式文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#oe-format-fileoe格式文件)加载OE文档。
2. 创建[客户端OE对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#client-oe-object客户端oe对象)：客户端基于OE文档创建客户端OE对象，实现OE文档与客户端OE对象的关联，并用于与服务端通信。创建客户端OE对象完成后需注册该对象回调以响应OE服务端通知。
3. 启动OE Extension：在嵌入或者编辑OE文档时，OE客户端应用需通过调用OE框架层[content_embed_proxy.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-content-embed-proxy-h)接口，通知OE服务端启动OE Extension组件。
4. 注册OE Extension回调：当OE服务端应用的OE Extension组件启动后，需在OE Extension组件的入口函数中注册OE Extension回调，以响应客户端请求。
5. 注册[服务端OE对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-kit-terminology#server-oe-object服务端oe对象)回调：当OE服务端应用的OE Extension组件启动后，客户端OE对象将会与服务端OE对象绑定，此时需注册服务端OE对象回调函数，以响应OE客户端的请求。
6. 获取OE文档快照：当OE客户端嵌入OE文档时，该文档在OE客户端界面中可能呈现为文档快照（Snapshot），当OE Extension被启动后，OE客户端会向服务端获取文档快照。
7. 编辑OE文档：当OE Extension被启动后，OE客户端会通知OE服务端编辑OE文档，此时OE服务端应用需启动对应的UIAbility编辑文档。

