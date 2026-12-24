# 配置预加载

安装预加载、周期性预加载和跳链安装预加载需分别进行配置，且三者均可通过云函数和开发者服务器（即HTTPS请求）两种数据来源方式来实现。

对于不同类型的开发者，支持的数据来源方式有所不同：

* 个人开发者：数据来源默认选择云函数，且仅支持通过云函数来实现预加载。需要开通云函数服务并创建函数才可以配置。

* 非个人开发者：数据来源支持云函数和开发者服务器两种。可根据实际需要进行选择。

下文介绍如何配置两种数据来源方式的预加载实现。

## 数据来源为云函数

### 前提条件

* 已[开通预加载服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-enable-prefetch)。

* 已[创建函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-create-and-config-function)。

### 绑定云函数

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。

2. 在左上角的应用列表中选择需要配置预加载的HarmonyOS应用/元服务。

3. 在左侧导航栏选择"开放能力配置 > 预加载"，进入预加载页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/1CJOj2fTRFuykwDkBy2Bcg/zh-cn_image_0000002840745833.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2DC469B8DB7E02E53EA9E7EC4A9B15239570B54F402E035E26D1EFEEFA1637B)
4. 根据实际需要，在"周期性预加载"、"安装预加载"或者"跳链安装预加载"区域，"数据来源"选择"云函数"，然后点击"函数名称"后的"修改"。

   > 说明
   > * 跳链安装预加载仅支持在HarmonyOS应用中调用。
   >
   > * 由于跳链安装预加载功能需要使用App Linking Kit提供的延迟链接能力，因此在配置跳链安装预加载之前，请务必先完成延迟链接的开发。具体请参见[通过延迟链接跳转至应用详情页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/applinking-deferredlink)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Znaq5MsVRTa8LJRzHTTCpQ/zh-cn_image_0000002840625843.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E7C01D8123E0E8CEF2EE06ADAE0BEBE1C112A9911DE4C540ADDDC95BDDD9850)
5. 以"周期性预加载"为例，在"函数名称"下拉框选择实现周期性预加载的函数名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/gkfsn0P-SQKHEdXROxrOkQ/zh-cn_image_0000002812585988.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=952E208632FA363DCCCB94CC092A691C272B499BC8688A0F9E6E2022321515A4)
6. 点击"保存"完成周期性预加载配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/x4QePnMPR2qZVsLpiDot9A/zh-cn_image_0000002812745992.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=D251463EA8AAC56867A4DC97F629406C26B069333671C60462882EA196BFE589)
7. 若配置"安装预加载"或"跳链安装预加载"，重复步骤4-6即可。

8. （可选）若后续需要修改绑定的云函数，只需点击"函数名称"后的"修改"进行更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/mOj167AmQbGqiUEKSpkGSw/zh-cn_image_0000002840745835.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F52CFBAED6AB273F49B2035A1ECFDF403CEFDE36C80D2EAD758A0E96CC650B7)

## 数据来源为开发者服务器

### 前提条件

已[开通预加载服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-enable-prefetch)。

### 配置服务器地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。

2. 在左上角的应用列表中选择需要配置预加载的HarmonyOS应用/元服务。

3. 在左侧导航栏选择"开放能力配置 > 预加载"，进入预加载页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/WXlRcVFTSNii96Q_-MaYUg/zh-cn_image_0000002840745833.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=9934BCA81FEC6404F1D1C3D143A147A0BFBF4185436ACB6299F5D35DC5F1B01C)
4. 根据实际需要，在"周期性预加载"、"安装预加载"或者"跳链安装预加载"区域，"数据来源"选择"开发者服务器"。

   > 说明
   > * 跳链安装预加载仅支持在HarmonyOS应用中调用。
   >
   > * 由于跳链安装预加载功能需要使用App Linking Kit提供的延迟链接能力，因此在配置跳链安装预加载之前，请务必先完成延迟链接的开发。具体请参见[通过延迟链接跳转至应用详情页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/applinking-deferredlink)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/8VtTeHwLQa2AVlnSCppDHQ/zh-cn_image_0000002840625845.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA67E92237C84E1C874DEBE316FBAB1CD2D82108544A91F4D350143D4E0BE32)
5. 点击"下载地址"后的"修改"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/JSRA5shWT3GecigZpYvQ2g/zh-cn_image_0000002812585990.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4108B9BE4E75129ED103490B0E225948C60C604620E4BE5A9AC827491445AF2)
6. 以"周期性预加载"为例，"下载地址"以"https://"开头，输入框中输入服务器地址，配置完成后点击"保存"。

   需要注意以下几点：
   * 仅支持填写一个服务器地址，需包含预加载资源接口路径，如图中示例：prefetchData。

   * 域名：须填写完整的域名。例如www.example.com，不可写为example.com。

   * IP地址：须填写准确的IP地址，确保没有输入错误。

   * 端口号：如果要指定端口号，可在服务器地址后面以冒号分隔，例如https://www.example.com:443。HTTPS协议的默认端口号（443）可以省略。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/Ymn2rhFZTiiJUhzdAVTBVA/zh-cn_image_0000002812745994.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0FFF9629BCFB2713366601780F52109EED7D14BF53720211F1E02C82F170F38)

   后续HarmonyOS 开发者中心会周期性地向该处配置的开发者服务器（即下载地址）发起一个HTTP GET请求，其中包含的query参数请参考[开发者服务器接口规范](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-prefetch-cloud-interdev#开发者服务器接口规范)，获取到数据后会将整个HTTP body缓存在本地。
   > 说明
   > * 开发者服务器接口返回的数据内容需仅包含文本、图片、视频、音频等供页面展示的静态资源，不支持包含代码、脚本等动态数据。
   >
   > * 开发者服务器接口返回的数据类型为其自定义格式的JSON或字符串数据，大小需限定在3MB以内。

7. 若配置"安装预加载"，重复步骤4-6即可。

8. （可选）若后续需要修改下载地址，只需点击"下载地址"后的"修改"进行更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/yD7h8hxYTYCd3uffwlT9UA/zh-cn_image_0000002840745837.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=31407DF6DA01324ADC612E3F8746DC10790283BFFB6E8E5DBB5E7199192C22D5)

