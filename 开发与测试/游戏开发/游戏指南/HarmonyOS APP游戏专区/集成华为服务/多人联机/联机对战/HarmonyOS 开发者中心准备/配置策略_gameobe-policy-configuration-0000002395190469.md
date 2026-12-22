# 配置策略

联机对战服务为每款游戏提供了房间管理功能，您可以在控制台对房间延时解散、玩家掉线重连时间进行设置。

## 前提条件

* 您已[开通联机对战服务](https://developer.huawei.com/consumer/cn/doc/games-guides/gameobe-enable-0000002395350369)。
* 您已规划房间延时解散和玩家掉线重连时长。 说明
  >
  > 时长可设置范围为0秒~180秒，"延时解散时长"应大于"允许掉线重连时长"。

## 解散策略

为了防止程序运行过程中存在大量的空闲房间实例，您可以在HarmonyOS 开发者中心设置房间的解散策略。当房间内玩家全部掉线时，超过设置的延时解散时长，房间将自动解散并释放。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"。
2. 点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/CnXIL-WxQaqIRU4JfT_HcA/zh-cn_image_0000002765379054.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FBB32BAD4177AB4638C048F3BD9F40D897E5F3A90D8EAF345CD6FC6A0502E12)，在列表中选择您的游戏应用。

3. 在左侧导航栏中选择"开放能力配置 > 联机对战服务"或点击顶部搜索按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/vrhBohJKSp6OKN1N-GmdJQ/zh-cn_image_0000002794657843.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=842936110051E06193DE207C8FD3F4C706EAAE353CD9351CC91964F7C707FA0E)搜索"联机对战服务"，进入联机对战服务页面。

4. 选择"房间管理 > 解散策略"，点击房间对应"操作"列的"编辑"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/T624Xi30RSm378ZLZFC_5w/zh-cn_image_0000002510959640.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2723255F36BCFDC0405FE34290E18CE1DD83F8829BC552C2EE361EC572DE5061)

5. 设置"延时解散时长"，完成后点击"提交"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/0CVl96lbSdSp1M1bwF4wcg/zh-cn_image_0000002511119642.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=E32E7084EE0E626CACFF17B2A4E083DFB850E7CCC8D10A2F323A5217EC7B638F) 说明
   > * "延时解散时长"默认为0秒，当房间内玩家全部掉线时，房间将自动立即解散并释放。最长可设置为180秒。
   > * "延时解散时长"应大于[重连策略](#section172221948194413)中设置的"允许掉线重连时长"。

## 重连策略

在游戏过程中，因网络状况、操作不当等原因，可能会导致玩家掉线。为此，您可以在HarmonyOS 开发者中心定义玩家掉线重连的延时时间。当房间内玩家掉线后，在设置的允许掉线重连时长内，仍可以重新回到房间继续游戏。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"。
2. 点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/5MSz5T14RZGPjjpaAvr52w/zh-cn_image_0000002794657847.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6393E0C89D8AF40A79CF59ED8F791D2A3026F0872B8E790C2F9A088B6FDF114C)，在列表中选择您的游戏应用。

3. 在左侧导航栏中选择"开放能力配置 > 联机对战服务"或点击顶部搜索按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/xyANJqsuQKmRCXeihTzOcA/zh-cn_image_0000002794577623.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=9514791EAA2EFE0CB34EEBC55C54D1A6249C9056C620FFAE4C16E467F15447AA)搜索"联机对战服务"，进入联机对战服务页面。

4. 选择"房间管理 > 重连策略"，点击房间对应"操作"列的"编辑"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/goWESRQcQ8Gv5Mr059OcZQ/zh-cn_image_0000002542719607.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3963EF3BA5542C20D6DD1EA426D5DCCC8D3C498507BF8F7F3F2BF5C4A31EB536)

5. 设置"允许掉线重连时长"，完成后点击"提交"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/waDciNEbRiiCIL80R2bv_g/zh-cn_image_0000002542599607.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFE6502D5CE4EAE899D3DFC5E2C8E81C76E7814440DAFCD352F27AB772EDA0C4) 说明
   > * "允许掉线重连时长"默认为180秒（最长），最短可设置为0秒。超过设置的"允许掉线重连时长"，玩家将无法回到房间继续游戏。如果设置为0秒，则房间内玩家掉线后，无法回到房间继续游戏。
   > * "允许掉线重连时长"应小于[解散策略](#section3726630194418)中设置的"延时解散时长"，否则玩家将可能无法重连，报错信息为：[ROOM_NOT_EXIST](https://developer.huawei.com/consumer/cn/doc/games-references/gameobe-errorcode-js-0000002361516108#ZH-CN_TOPIC_0000002361516108__p05805518562)。

