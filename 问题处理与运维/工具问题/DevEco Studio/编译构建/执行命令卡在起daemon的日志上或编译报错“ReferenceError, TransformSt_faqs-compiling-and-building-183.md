# 执行命令卡在起daemon的日志上或编译报错"ReferenceError, TransformStream is not defined in hvigorfile: XXX"

**问题现象**

流水线或命令行中执行命令后在起daemon的日志上：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/6-u43z6xSk2ZhKvHYR5_Bg/zh-cn_image_0000002654798019.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=07DAF443FA523480982EE695E3FEB0826926C605BFBC6A60947F1F5C88BD8C6A)

或者是流水线或命令行中编译报错：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/OyCfjscsT0etxynGxOTdSg/zh-cn_image_0000002624638572.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=438C0A6F71549641E80827E2AF652E19E61FB017A569707371C6CCAF9C9840F0)

**问题原因**

编译不支持低于v18.0.0的Node.js版本。相关配置查看[配置Node.js环境变量](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-command-line-building-app)。

**解决措施**

1.确认流水线或计算机配置的Node.js的版本。

Windows通过cmd或Powershell运行， Mac或Linux系统通过终端（Terminal）运行：

```powershell
node -v
```

查看输出：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/zaKvZckHRRmhXRbRDMVKqw/zh-cn_image_0000002654837991.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2178E20CB1262B8E9497D0641EB793A18AEF798477F397E27FBC492F8114085)

2.如果流水线或计算机配置的Node.js的版本低于v18.0.0，推荐使用DevEco Studio或Command Line Tools自带的Node.js包来配置系统变量。

Windows系统打开环境变量的配置，将DevEco或Command Line Tool自带的Node.js包的路径添加进系统变量的Path中。如果是通过NODE_HOME配置的，可以直接修改NODE_HOME配置的路径。若系统中已存在其他Node.js版本，需将工具自带的Node.js路径添加至Path变量的最前端，确保优先使用该版本；通过NODE_HOME配置时，需检查Path中是否包含%NODE_HOME%/bin（Windows）或$NODE_HOME/bin（Mac/Linux）以确保生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/wfp-sXlsSsCEB-rjT_MdaQ/zh-cn_image_0000002624478680.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A2E644B6E5A0ED1040D10C954725774F4AF6A2F4DC15126B4C7367BAF5E0DA3)

Mac或Linux系统参考[配置Node.js环境变量](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-command-line-building-app)。

DevEco Studio的自带的Node.js的路径为DevEco Studio安装目录/DevEco Studio/tools/node。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/irTbKT_SRx-rPe3udGreAQ/zh-cn_image_0000002654798043.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=A099CF6C2F704535CDC1BD0282E9CAA22844C109229F110AB48F529510990DE0)

Command Line Tools自带的Node.js的路径为Command Line Tools安装路径/command-line-tools/tool/node。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/2nmQTZBbRgiC7Ghjsk1jfw/zh-cn_image_0000002624638594.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8FBA747088432B91625A57AF9D3D187A94DE9EE5BF765F78027B2049EC8F9AD "点击放大")

3.将自定义的Node.js版本升级为与DevEco Studio或Command Line Tools自带的Node.js版本一致。通过上述路径运行node -v查看版本，然后在Node.js官方网站中下载对应版本。下载地址为：https://nodejs.org/dist/v18.20.1/。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/BCaYC2ZkRvibmh0RjoAOpg/zh-cn_image_0000002654838001.png?HW-CC-KV=V1&HW-CC-Date=20261211T092745Z&HW-CC-Expire=31536000000&HW-CC-Sign=99771387749E146A8BF510CDEC16A337BA3218762CF1A1094B76D0648DB875F4)

