# 上架预检

## 应用上架预检（本地）

**应用上架预检（本地）：**基于鸿蒙应用上架质量标准构建的一键式自动化测试服务，提供兼容性、性能、稳定性、UX、功耗专项基础质量的专业检测报告，帮助用户识别应用的基础质量问题。

**创建任务**

步骤1：打开DevEco Testing客户端，左边菜单栏选择"测试服务"找到"上架预检"，点击"应用上架预检（本地）"卡片，进入任务创建界面。

步骤2**：**进入任务创建界面后，配置任务参数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/j6tx_onKTt-5c8DLAAagSA/zh-cn_image_0000002663932313.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA305E27744DDAA6CF54BF1C665A76FC21BCBDC7BD3792090847494C0872FF94)

* 任务名称：用于标识任务，系统会根据时间生成默认任务名，支持自定义修改。
* 备注信息：填写任务备注信息，便于快速筛选报告。
* 测试设备：选择待测设备，最多可选择3台相同类型的设备并发执行，提高测试效率；支持 HarmonyOS 5.0及以上版本。

> 说明
>
> 任务模式分为"自定义预检"与"综合预检"。"自定义预检"可自定义选择执行的专项及参数；"综合预检"执行全部专项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/ynEtFvnARfyL8ACe73alDg/zh-cn_image_0000002663932311.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4B04E44C675CD2CE0B7F68BC04BB6441C7225E3A2B726851B702C33C500442E "点击放大")

**自定义预检：**

自定义策略：选择本次测试的专项和对应的参数。

* 兼容性：选择是否测试安装卸载场景。
* 功耗：无特殊参数。
* 性能：选择启动测试次数（对应用进行启动测试）、遍历时长。
* UX：选择遍历时长。
* 稳定性：选择测试时长。
* 应用包名：选择设备中已安装的应用包名。
* 应用类别：选择应用所属的分类。
* 选择应用包：选择与待测应用相同的应用包文件用于测试静态检查项，仅支持.hap或.zip文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/o-Z7d_3FQGeiuDl4kMdb8Q/zh-cn_image_0000002664012369.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C32225E5CA7430F0967BB3CAC06DE0EBC5E80B5B8E04F5A0919C87C9E246134 "点击放大")

**综合预检**

* 应用包名：选择设备中已安装的应用包名。
* 应用类型：选择应用所属的分类。
* 选择应用包：选择与待测应用相同的应用包文件用于测试静态检查项，可选.hap、.zip文件。

步骤3**：**配置完成后，点击创建任务按钮开始测试。

**测试执行**

创建任务后，将会跳转到执行页，执行测试环境初始化操作。初始化完成后，开始检测应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/i237dz7VTv2IS2NM8eqS5Q/zh-cn_image_0000002633533234.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9BDA559A0E9A0D2F5760A8EBA84F79F72BD5D88B0E06A2BD04DCF797D74031A "点击放大")

测试页面支持查看各测试项以及测试状态。每个测试完成后，点击查看按钮可以查看各测试项详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/VCZqvY4ZQ7y4ab-R8oYgsA/zh-cn_image_0000002633533236.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=25798327BBE23789291CDD264EE4F11E0D2080909134135478E768B8203131C5 "点击放大")

**测试报告**

测试报告：任务信息包含：任务名称、任务类型、测试时间等。点击打开目录按钮可导出报告。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/3kzbVSVRRU6LYURja8AlIA/zh-cn_image_0000002664012361.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=956FEE858536DEE7A17AA41BCFC0DB42C27C1A49E51A6830AF531081D4992487 "点击放大")

应用信息：包含应用名称、版本等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/UbsAlMMOT7WzCALLdKWc6g/zh-cn_image_0000002633693146.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC3D43599A5660B5084C4EFEC3C76A0915884DCF77628BC64767FFDEECB8C147 "点击放大")

测试总览：专项测试的基础质量满足度与总体测试结论。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/vjYTsqH5RJG6frd-wT4ZfQ/zh-cn_image_0000002633693152.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ADC7B196576B833D65F7075295A6940D32C50F186BCCCE924C7102006216D95 "点击放大")

测试详情：专项测试结果详情。

**兼容性测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/8HI2dLFxScOjSyJsyaTRHw/zh-cn_image_0000002664012365.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A60C04043D035FA6297BBEE3AA12556E2109DB26DBD6B7B9FB696114532D23C "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/PyVqQoO_S9GKwLrwOtHR2A/zh-cn_image_0000002633693144.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0106DA35D10C603529EA3EE67139FA97FFB0A91AC18E0C4C290088D234285B9 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/KDHRc6o5RG-Yejj6uTw8FQ/zh-cn_image_0000002663932309.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F24E4CD444100E661E88C9F7E800030D727FD74A13652096BA624DD10096081 "点击放大")

**功耗测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/G4ZKO1jrT0uuUhrNuii-Ig/zh-cn_image_0000002664012367.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=940F95792955450274B477E5CBD90489C505453B0AABB6CADF588390E6F45F3D "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/vtizDevfRA6pay0vxI3HXA/zh-cn_image_0000002633533228.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A111B8D9E88B4FDB650082CB9BED48EBEC4B2097FB3229FA30E7371482ED7AAB "点击放大")

**性能测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/WfqFW2BSRNWzsIL7touslA/zh-cn_image_0000002633533232.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E0BD077BB6DA8FF560FF8F38995669DCB2CD8888407F839DA17427DBD14D9E6 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Al9agZnrTxmuW2wiyOHjrw/zh-cn_image_0000002633693142.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E132B53D68E69EACDB8CD2D125C3952415079EA892A554AA137BBB31F17178CE "点击放大")

**UX测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/5llPPsErQeyfasgSFCVg_A/zh-cn_image_0000002664012363.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=539CC905E3F4550DF7F21EC96FE7E8F4E00F837894B837CAE3055611E07BC7BD "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/ORygYx_dRAq5t7TRqWHN5w/zh-cn_image_0000002663932307.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=625DCB16B5DA3373F7784E3D1461130821BEB7DC61B42482C75EE6A753BB50F7 "点击放大")

**稳定性测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/FJ9YFfWDT7ukIBp53KvTsQ/zh-cn_image_0000002633693148.png?HW-CC-KV=V1&HW-CC-Date=20261127T101230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B18A4FA40FB9B8E150E747D83E8FF3AC9E2B4117E84EF66B6CFEF01F6218F81 "点击放大")
> 说明
>
> 更多测试服务详情，请前往DevEco Testing客户端->测试服务->上架预检->应用上架预检（本地）->任务创建页->测试指南中查询。

