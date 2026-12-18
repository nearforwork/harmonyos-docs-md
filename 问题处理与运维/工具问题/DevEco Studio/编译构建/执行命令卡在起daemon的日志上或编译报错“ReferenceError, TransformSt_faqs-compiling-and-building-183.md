# 执行命令卡在起daemon的日志上或编译报错"ReferenceError, TransformStream is not defined in hvigorfile: XXX"

**问题现象**

流水线或命令行中执行命令后在起daemon的日志上：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/6-u43z6xSk2ZhKvHYR5_Bg/zh-cn_image_0000002654798019.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=1483820EA73645A3D0BB174C04477C83A97E91E23ABFF6DA2AED2D33A47CDD87)

或者是流水线或命令行中编译报错：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/OyCfjscsT0etxynGxOTdSg/zh-cn_image_0000002624638572.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E048DEF13467DE1DCD2F5020E0893E77198612467B2D3C507F9DFB3264942D9)

**问题原因**

编译不支持低于v18.0.0的Node.js版本。相关配置查看[配置Node.js环境变量](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-command-line-building-app)。

**解决措施**

1.确认流水线或计算机配置的Node.js的版本。

Windows通过cmd或Powershell运行， Mac或Linux系统通过终端（Terminal）运行：

```powershell
node -v
```

查看输出：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/zaKvZckHRRmhXRbRDMVKqw/zh-cn_image_0000002654837991.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C93176F153D050D13CD86F8D27A1F8FC706EA6EAA400F33E9ACBD0756A8B71B)

2.如果流水线或计算机配置的Node.js的版本低于v18.0.0，推荐使用DevEco Studio或Command Line Tools自带的Node.js包来配置系统变量。

Windows系统打开环境变量的配置，将DevEco或Command Line Tool自带的Node.js包的路径添加进系统变量的Path中。如果是通过NODE_HOME配置的，可以直接修改NODE_HOME配置的路径。若系统中已存在其他Node.js版本，需将工具自带的Node.js路径添加至Path变量的最前端，确保优先使用该版本；通过NODE_HOME配置时，需检查Path中是否包含%NODE_HOME%/bin（Windows）或$NODE_HOME/bin（Mac/Linux）以确保生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/wfp-sXlsSsCEB-rjT_MdaQ/zh-cn_image_0000002624478680.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FAC3D2192886281D2D381B3970991CCD49F0D3A6E47D3E81792DB8D92F4EB59)

Mac或Linux系统参考[配置Node.js环境变量](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-command-line-building-app)。

DevEco Studio的自带的Node.js的路径为DevEco Studio安装目录/DevEco Studio/tools/node。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/irTbKT_SRx-rPe3udGreAQ/zh-cn_image_0000002654798043.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FF9BE47D4889E40C5CDFA2165B944AF8F2350E86175114E34C8441BBCA98C3D)

Command Line Tools自带的Node.js的路径为Command Line Tools安装路径/command-line-tools/tool/node。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/2nmQTZBbRgiC7Ghjsk1jfw/zh-cn_image_0000002624638594.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE40C05F6C97E3038E273A1EA627253708312EFEF28AA262641FA001DD4334F "点击放大")

3.将自定义的Node.js版本升级为与DevEco Studio或Command Line Tools自带的Node.js版本一致。通过上述路径运行node -v查看版本，然后在Node.js官方网站中下载对应版本。下载地址为：https://nodejs.org/dist/v18.20.1/。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/BCaYC2ZkRvibmh0RjoAOpg/zh-cn_image_0000002654838001.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCD84F4EEFE8BB559A594B5E3853454C37E8AE6DE082A3F7E13440A2E8307FFF)

