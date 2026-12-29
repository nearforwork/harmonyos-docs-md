# 上架预检

## 应用上架预检（本地）

**应用上架预检（本地）：**基于鸿蒙应用上架质量标准构建的一键式自动化测试服务，提供兼容性、性能、稳定性、UX、功耗专项基础质量的专业检测报告，帮助用户识别应用的基础质量问题。

**创建任务**

步骤1：打开DevEco Testing客户端，左边菜单栏选择"测试服务"找到"上架预检"，点击"应用上架预检（本地）"卡片，进入任务创建界面。

步骤2**：**进入任务创建界面后，配置任务参数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/j6tx_onKTt-5c8DLAAagSA/zh-cn_image_0000002663932313.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9BAE163B9F0D2B6206DB6FB5101D48D578FDA8346479A676DE5CE94308D74DD)

* 任务名称：用于标识任务，系统会根据时间生成默认任务名，支持自定义修改。
* 备注信息：填写任务备注信息，便于快速筛选报告。
* 测试设备：选择待测设备，最多可选择3台相同类型的设备并发执行，提高测试效率；支持 HarmonyOS 5.0及以上版本。

> 说明
>
> 任务模式分为"自定义预检"与"综合预检"。"自定义预检"可自定义选择执行的专项及参数；"综合预检"执行全部专项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/ynEtFvnARfyL8ACe73alDg/zh-cn_image_0000002663932311.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=85E681781E4E9A6CFA1DA7BAFB36F5E5F15AD3252D17FC477767A132F1629533 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/o-Z7d_3FQGeiuDl4kMdb8Q/zh-cn_image_0000002664012369.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C58C4C1200029846B27BE672A95206122404DC03DE58BC20A72507862FCDE7 "点击放大")

**综合预检**

* 应用包名：选择设备中已安装的应用包名。
* 应用类型：选择应用所属的分类。
* 选择应用包：选择与待测应用相同的应用包文件用于测试静态检查项，可选.hap、.zip文件。

步骤3**：**配置完成后，点击创建任务按钮开始测试。

**测试执行**

创建任务后，将会跳转到执行页，执行测试环境初始化操作。初始化完成后，开始检测应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/i237dz7VTv2IS2NM8eqS5Q/zh-cn_image_0000002633533234.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F64F563E7B413721E83F34639AFCD1A465ADBEA2B3ADE2AF3AE3F9454BE742C "点击放大")

测试页面支持查看各测试项以及测试状态。每个测试完成后，点击查看按钮可以查看各测试项详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/VCZqvY4ZQ7y4ab-R8oYgsA/zh-cn_image_0000002633533236.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B7616B0F63346877EDC6479D9052B183B4CD95EB2E4450CDD1FA308D8AD9320 "点击放大")

**测试报告**

测试报告：任务信息包含：任务名称、任务类型、测试时间等。点击打开目录按钮可导出报告。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/3kzbVSVRRU6LYURja8AlIA/zh-cn_image_0000002664012361.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A21127A175537A2FF7C80B75F52E4B055793AE3A57764F69EBD8076BA09808B0 "点击放大")

应用信息：包含应用名称、版本等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/UbsAlMMOT7WzCALLdKWc6g/zh-cn_image_0000002633693146.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=06F599E6036210B03B9D9BA5ED3E9BA9013879C56544BBCC8C37F16720E8925B "点击放大")

测试总览：专项测试的基础质量满足度与总体测试结论。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/vjYTsqH5RJG6frd-wT4ZfQ/zh-cn_image_0000002633693152.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FAB304FF49A114830CE8DD975187D6C2A68EE276128F954B6324ECC128849EB "点击放大")

测试详情：专项测试结果详情。

**兼容性测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/8HI2dLFxScOjSyJsyaTRHw/zh-cn_image_0000002664012365.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E7995F7E2E34B1959AEC78F8B39CD6AA004A7C5F382570EB8E05A664B3BE8CE "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/PyVqQoO_S9GKwLrwOtHR2A/zh-cn_image_0000002633693144.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=64C0E8C7350904F1C48179F6613A268769C5300679C99FAE0FD384D572519C25 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/KDHRc6o5RG-Yejj6uTw8FQ/zh-cn_image_0000002663932309.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=567734C928E1A8F9083B72919DC1D705807944F4D176D15818E3EE48DDEF3591 "点击放大")

**功耗测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/G4ZKO1jrT0uuUhrNuii-Ig/zh-cn_image_0000002664012367.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA722BB4A5763DF9E64461BCE272FF9B121302EEC344C069F69DC0096753E71D "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/vtizDevfRA6pay0vxI3HXA/zh-cn_image_0000002633533228.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F337FC3FAB28CC3466A691F348CA0C415BB6F538978243D6F22E7DF85420C15F "点击放大")

**性能测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/WfqFW2BSRNWzsIL7touslA/zh-cn_image_0000002633533232.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9725223DE670C8CEE2C62C6693448912263979DBFBCE85F579ABC7CBEB916631 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Al9agZnrTxmuW2wiyOHjrw/zh-cn_image_0000002633693142.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A64888D0B132E71AE88AE76598F525564340B1F13B103955403737F1C754F02E "点击放大")

**UX测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/5llPPsErQeyfasgSFCVg_A/zh-cn_image_0000002664012363.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7F5DE227961F59C34189966CCE6E349677ACCC6B746A46A51A2891173AFDD28 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/ORygYx_dRAq5t7TRqWHN5w/zh-cn_image_0000002663932307.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=32554A03BA8BD69AD44891E98CD8DECFE20FDAFFB2AE42165289FD11DE487932 "点击放大")

**稳定性测试：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/FJ9YFfWDT7ukIBp53KvTsQ/zh-cn_image_0000002633693148.png?HW-CC-KV=V1&HW-CC-Date=20261229T084430Z&HW-CC-Expire=31536000000&HW-CC-Sign=313E6FB54D810C46C61405576317AC812516E83C51064A3A5D440FF10BB2F317 "点击放大")
> 说明
>
> 更多测试服务详情，请前往DevEco Testing客户端->测试服务->上架预检->应用上架预检（本地）->任务创建页->测试指南中查询。

