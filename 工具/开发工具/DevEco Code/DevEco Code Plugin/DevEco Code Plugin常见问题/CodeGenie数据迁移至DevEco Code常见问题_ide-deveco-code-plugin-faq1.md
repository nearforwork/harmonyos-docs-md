# CodeGenie数据迁移至DevEco Code常见问题

## CodeGenie数据迁移使用到的数据路径

**CodeGenie数据目录**

* macOS：~/Library/Application Support/Huawei/DevEcoStudio<版本>/codegenie/

* Windows：C:/Users/<用户名>/AppData/Roaming/Huawei/DevEcoStudio<版本>/codegenie/

**DevEco Code存储根目录**

* macOS：~/Library/Caches/Huawei/DevEcoStudio<版本>/deveco-code/v1/


* Windows：C:/Users/<用户名>/AppData/Local/Huawei/DevEcoStudio<版本>/deveco-code/v1/

## 迁移窗口提示迁移Skill或MCP配置到DevEco Code

**问题现象**

未配置CodeGenie数据，安装和打开DevEco Code插件后，出现迁移窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/t6BlVR75Tjet9GWI03gxbQ/zh-cn_image_0000002793022502.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA8403E6E3537576690B4F4566C6211B80A107D258658BC1B029A5BF0A6198A2)

**解决措施**

打开[CodeGenie数据目录](#section1772610318144)确认是否存在需要迁移的数据，如果需要迁移，点击**Start Migration** ；如果不需要迁移，点击**Don't remind me**。

## 迁移窗口提示中的DevEco Studio与打开的DevEco Studio版本号不一致

**问题现象**

迁移窗口提示中的DevEco Studio版本与本地打开的DevEco Studio版本号不一致。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/-3eVP3tGTWuyEywUCAXM9g/zh-cn_image_0000002821822445.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=444BDFAA6B26EEF0A23FEDDF60AA2520A875187CA11D8EF14AFB580B9FC7E8D8)

**解决措施**

该标注仅用于标识迁移数据来源的DevEco Studio版本，用户不用关注版本号问题。

打开[CodeGenie数据目录](#section1772610318144)确认是否存在需要迁移的数据，如果需要迁移，点击**Start Migration** ；如果不需要迁移，点击**Don't remind me**。

## 迁移窗口显示不同的数据来源信息

**问题现象**

迁移窗口显示的数据来源信息有多种情况：

* 情况一：不显示版本号
* 情况二：显示一个版本号（如Global configuration from DevEco Studio 26.0）
* 情况三：显示两个版本号（如Global Skill from DevEco Studio 26.0，MCP from DevEco Studio 6.1）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/3Ch7VfFzQ9GQm_PUC1r8BA/zh-cn_image_0000002792862544.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=851A51296124B42F09BBB42BB55B3DE6DC4388AF619B840D3FAE38F159A0DFEF)

**可能原因**

Skill和MCP是两类独立的数据，迁移时独立判断数据来源，可能分属不同的DevEco Studio版本。

迁移窗口数据来源信息的显示规则如下：

* 不显示版本号：Skill、MCP数据都来自于当前使用的DevEco Studio。
* 显示Global configuration from DevEco Studio X：Skill、MCP数据来自同一个非当前使用的其他版本的DevEco Studio。
* 显示Global Skill from DevEco Studio X，MCP from DevEco Studio Y：Skill、MCP数据来自不同版本的DevEco Studio。
* 显示Global Skill/MCP from DevEco Studio X：只有Skill/MCP中一类数据，仅显示其对应的DevEco Studio版本。

**解决措施**

该标注仅用于信息展示。

打开[CodeGenie数据目录](#section1772610318144)确认是否存在需要迁移的数据，如果需要迁移，点击**Start Migration** ；如果不需要迁移，点击**Don't remind me**。

## 从DevEco Studio版本的数据目录中迁移CodeGenie数据

**问题现象**

本地多个DevEco Studio版本数据目录中有CodeGenie数据，从哪个DevEco Studio版本的数据目录中迁移CodeGenie数据？

**解决措施**

显示的迁移数据来源规则如下，仅用于迁移信息展示。

1. Global Skill：取自有Skill文件的最高版本的DevEco Studio[数据目录](#section1772610318144)。
2. Project Skill：取自当前工程根目录下.codegenie/skills/。
3. MCP：取自数据库有真实数据存在的高版本的DevEco Studio[数据目录](#section1772610318144)。

## 点击迁移窗口中Don't remind me后，需再次重新迁移

**问题现象**

点击迁移窗口中Don't remind me后，需再次重新迁移。

**解决措施**

点击Don't remind me后，迁移标记文件（codegenie-migration.json）会记录当前工程的抑制状态，该文件位于[DevEco Code存储根](#section1772610318144)的config子目录下：

* macOS：~/Library/Caches/Huawei/DevEcoStudio<版本>/deveco-code/v1/config/codegenie-migration.json
* Windows：C:\Users\<用户名>\AppData\Local\Huawei\DevEcoStudio<版本>\deveco-code\v1\config\codegenie-migration.json

删除迁移标记文件，以及在工具左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/unC33_OrQyK4J_FNNr0MhQ/zh-cn_image_0000002792862534.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=105A62BADD803E6AD353A7433EF38CF3C1D60E0D60D5B9CDF3ADF8DF378C5F9A)按钮，折叠再展开DevEco Code，迁移窗口会再次出现。

删除该文件不会影响已经迁移的数据。

## 未配置MCP，迁移报告中有MCP解密失败、数据库不可读等相关报错，提示再次迁移

**问题现象**

未配置MCP，迁移报告中有MCP解密失败、数据库不可读等相关报错，迁移失败，迁移窗口会再次出现，提示再次迁移。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/P_gWdPXoTfOAs4-OHvHdHw/zh-cn_image_0000002821822447.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F778FD2B10D35AE261070A59DDA0727533230CD30BB9272DF1FD4A695A5BACA)

**可能原因**

CodeGenie把MCP配置加密存储在数据库中，解密需要本机的密钥文件（material）。

出现解密失败或数据库不可读的可能原因：密钥材料缺失或损坏；数据库文件损坏或被占用。

**解决措施**

方式一：退出和重新登录CodeGenie，重建密钥材料，点击**Retry Migration**。再迁移时，自动跳过成功条目，重新迁移失败条目。

方式二：在失败项详情页确认不需要迁移失败条目，则点击**Ignore Failed Items** ，以及点击**Retry Migration** **/Don't remind me**关闭迁移提示窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/FlJcpUrYS0aUESYGYovrog/zh-cn_image_0000002821822451.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=99A741B933030EF72F9287B127088D49693B8EA6D7B10D9A40BE3EB2F5800D33)

## 迁移结束后，迁移窗口再次出现

**问题现象**

现象一：已经完成迁移，打开另一个工程项目时，迁移窗口再次出现，提示Start Migration。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/vd1lE0ATQo6EsIOxq0zK1Q/zh-cn_image_0000002821822435.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=529A4B5FCFBC52339FE571E56C39EC568B34B8BA0E2EFE6BE0C103CC4A2581FC)

现象二：迁移出现失败项，迁移窗口再次出现，提示Retry Migration。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/j_gxWsHsRGGxmDVkXp2YYQ/zh-cn_image_0000002821742447.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FDBC2E383880A20A30172BF6B6D0940DFBDE2A7E95D552EAC767CB791DCE8C9)

**可能原因**

现象一：打开了一个含有工程技能的新工程。迁移完成标记是按工程记录的，MCP配置和全局技能只迁一次，而工程技能由每个工程项目单独记录。打开一个含有未迁移的工程技能的项目时，迁移窗口会再次出现。

现象二：上一次的迁移中有失败项，迁移窗口会再次出现提示用户Retry Migration。

**解决措施**

现象一：按提示对当前项目完成迁移即可。

现象二：对于失败项，可以在迁移详情窗口中选择忽略失败项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/YANxQAizQDCwuXZiulM60w/zh-cn_image_0000002793022508.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=C29783EF99883A4E5957FE9E11C041BAF54A135F2C8AEFC0B555FC768D70EAA4)

## 迁移后，Skill和MCP在哪里查看和管理

**问题现象**

迁移后，不清楚Skill和MCP在哪里查看和管理。

**解决措施**

Skill与MCP都存储在[DevEco Code 存储根](#section1772610318144)的config子目录下：

1. SKill 全局Skill在<[存储根](#section1772610318144)>/config/skills/<技能名>

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/ROSphNVOQTGNiTjZzmMPaQ/zh-cn_image_0000002793022512.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9F9AC108F82B5C5BC628D08275D845A82C4FBDCBC3CB4A3D20170A475C985FE)

   工程Skill在<[存储根](#section1772610318144)>/config/projects/<工程Hash>/.deveco/skills/<技能名>

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/JmyYRAKjSgyyoVxP1SR5DQ/zh-cn_image_0000002821742457.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F41652D2EAE1129C8B09EA128A25CD062BD894CD1BAA0D26D23B9921DED4D2D9)
2. MCP 配置 MCP配置信息存储在<[存储根](#section1772610318144)>/config/deveco.jsonc的mcp字段中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/b6mCBc_DQSWni2-t0_vjyg/zh-cn_image_0000002821822439.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1EE3F68D28F2396DB73F649C2480E4850F832357B0FEFBC6358A4521637DBDA)

