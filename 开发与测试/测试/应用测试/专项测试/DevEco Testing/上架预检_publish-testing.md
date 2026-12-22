# 上架预检

## 应用上架预检（本地）

**应用上架预检（本地）：**基于鸿蒙应用上架质量标准构建的一键式自动化测试服务，提供兼容性、性能、稳定性、UX、功耗专项基础质量的专业检测报告，帮助用户识别应用的基础质量问题。

**创建任务**

步骤1：打开DevEco Testing客户端，左边菜单栏选择"测试服务"找到"上架预检"，点击"应用上架预检（本地）"卡片，进入任务创建界面。

步骤2**：**进入任务创建界面后，配置任务参数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/j6tx_onKTt-5c8DLAAagSA/zh-cn_image_0000002663932313.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DA8500D66EFC4113EBA36FB537B28E691E6828E69B8D965511C4A0E3B950E9F)

* 任务名称：用于标识任务，系统会根据时间生成默认任务名，支持自定义修改。
* 备注信息：填写任务备注信息，便于快速筛选报告。
* 测试设备：选择待测设备，最多可选择3台相同类型的设备并发执行，提高测试效率；支持 HarmonyOS 5.0及以上版本。

> 说明
>
> 任务模式分为"自定义预检"与"综合预检"。"自定义预检"可自定义选择执行的专项及参数；"综合预检"执行全部专项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/ynEtFvnARfyL8ACe73alDg/zh-cn_image_0000002663932311.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED1AC3A55066FEA564FAD0B8A245EF241AF5FB1A6F47BC9DD422148497304181 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/o-Z7d_3FQGeiuDl4kMdb8Q/zh-cn_image_0000002664012369.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F60F540F51ECFB7DA08E6FC97FE271E6339A9E9D8B760CB5A1259887C367EE4 "点击放大")

**综合预检**

* 应用包名：选择设备中已安装的应用包名。
* 应用类型：选择应用所属的分类。
* 选择应用包：选择与待测应用相同的应用包文件用于测试静态检查项，可选.hap、.zip文件。

步骤3**：**配置完成后，点击创建任务按钮开始测试。

**测试执行**

创建任务后，将会跳转到执行页，执行测试环境初始化操作。初始化完成后，开始检测应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/i237dz7VTv2IS2NM8eqS5Q/zh-cn_image_0000002633533234.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C2F6E409C82877F165AF61678C0474790EEB40D33E29B613DB241E8FF44B826 "点击放大")

测试页面支持查看各测试项以及测试状态。每个测试完成后，点击查看按钮可以查看各测试项详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/VCZqvY4ZQ7y4ab-R8oYgsA/zh-cn_image_0000002633533236.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=6880028B587B055FF7320783B4EE2FB47C0DCDF3A478383E01935998D3F94454 "点击放大")

**测试报告**

测试报告：任务信息包含：任务名称、任务类型、测试时间等。点击打开目录按钮可导出报告。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/3kzbVSVRRU6LYURja8AlIA/zh-cn_image_0000002664012361.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=130960FB509B87976569C2E9A5DE79DB7E67E3F3DA6DFE6ABC137F9B3F09753E "点击放大")

应用信息：包含应用名称、版本等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/UbsAlMMOT7WzCALLdKWc6g/zh-cn_image_0000002633693146.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7E86B9C9C68EDB2C5AA18EFFD666E5129AE4FD0B7B5D1731EFA1E44B45CDE0C "点击放大")

测试总览：专项测试的基础质量满足度与总体测试结论。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/vjYTsqH5RJG6frd-wT4ZfQ/zh-cn_image_0000002633693152.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D1ED4B828977B1FB942438F6688E6708374B9B27345A7DADBA69E1F6B229E6D "点击放大")

测试详情：专项测试结果详情。

**兼容性测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/8HI2dLFxScOjSyJsyaTRHw/zh-cn_image_0000002664012365.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=996ECB07B500701D001C131B528D62810D92F8CC73F169CC53D5F8010EA307FA "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/PyVqQoO_S9GKwLrwOtHR2A/zh-cn_image_0000002633693144.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=763614F731260ABB9E0B045764A5DBB5E9E5555261BE2709366BAE34E67AE605 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/KDHRc6o5RG-Yejj6uTw8FQ/zh-cn_image_0000002663932309.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=809A41D65425B8FF72E47D7A0DB3E99A1C0F22863D56FB7681181C8C6067C724 "点击放大")

**功耗测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/G4ZKO1jrT0uuUhrNuii-Ig/zh-cn_image_0000002664012367.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FCE8F19A8590FCD86F5A7E1BC25BEBBBD08DB4F87563BDA7432971378E773CB "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/vtizDevfRA6pay0vxI3HXA/zh-cn_image_0000002633533228.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0152B4CB896EDAA3A02074DAA70E5F12D6AEAECB0FF3EF48DF73EABEC1B9C98A "点击放大")

**性能测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/WfqFW2BSRNWzsIL7touslA/zh-cn_image_0000002633533232.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8CFCAE9EF5B6862294C254D14BE40C47FB07EB2D877C29F4E02099BB75B7B8D "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Al9agZnrTxmuW2wiyOHjrw/zh-cn_image_0000002633693142.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=8163F1FBE58FFC83EDFC0A01894E98E3C321D7AFE8991700FA194ED40530E73D "点击放大")

**UX测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/5llPPsErQeyfasgSFCVg_A/zh-cn_image_0000002664012363.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F51DBD2C9CFCDC2711F3EA8F2E1B09E3D23B8794FBCC7726F61BFCD3880292A0 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/ORygYx_dRAq5t7TRqWHN5w/zh-cn_image_0000002663932307.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=03CF27CE90049F4C6956F8FDBBA5B048541AF961F78AAC458A13833A696D494C "点击放大")

**稳定性测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/FJ9YFfWDT7ukIBp53KvTsQ/zh-cn_image_0000002633693148.png?HW-CC-KV=V1&HW-CC-Date=20261222T090830Z&HW-CC-Expire=31536000000&HW-CC-Sign=04A8B073FE157DE7FD4BA941350B0CD175ABAFFB04A212E7281B255A6800C13C "点击放大")
> 说明
>
> 更多测试服务详情，请前往DevEco Testing客户端->测试服务->上架预检->应用上架预检（本地）->任务创建页->测试指南中查询。

