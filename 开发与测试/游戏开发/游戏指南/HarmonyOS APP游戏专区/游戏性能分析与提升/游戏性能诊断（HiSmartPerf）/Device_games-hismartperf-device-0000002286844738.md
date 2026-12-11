# Device

手机/平板设备成功连接电脑端的HiSmartPerf-Editor后，将自动安装HiSmartPerf-Device工具。工具操作简单，支持采集游戏基础的性能指标，例如FPS、功耗、温度、负载等。若想快速了解游戏的整体性能状况，建议优先考虑 HiSmartPerf-Device工具测试游戏性能。

## 采集性能数据

1. 在手机/平板端点击桌面SmartPerf应用图标打开HiSmartPerf-Device工具。
2. 设置采集要求。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/grCtQ5qOQGC3P4SLhYMsrg/zh-cn_image_0000002382055129.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB8C322184D0B7308B587965055BDDB746A1BE0615FC177AAE39B720EF32DEC2)

3. 采集性能数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/xEnZ3BJ3QaWqwolEWl0bAA/zh-cn_image_0000002382174837.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C0E7C0FBB756C2EEB2854136076B410A77C37B33842557AD11BD1FFA5F523DE)

## 查看测试报告

测试报告生成后，您可以在测试报告列表中，点击报告并在详情页查看性能数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/9mAcTd0TS0uRsKK07gusxw/zh-cn_image_0000002382174829.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6235889ADF01287498D4BAE1CC5E80AB29CBE2DBE0897D31B170E77EC275488)

## 手动上传测试报告

> 说明
>
> * 上传测试报告有自动上传和手动上传两种操作。
> * 在开始测试页面打开"自动上传报告"开关，采集结束后，报告会自动上传至云端。

首次使用上传测试报告功能，您需先登录华为开发者账号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/0NxOFwwIRpOcV2jF8F5d_g/zh-cn_image_0000002348294640.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A12FF47EBF073B0208B6270AD3D36A6C745469BF5CFDD1D323D29BB17D30F55E)

## 分享测试报告

您可以在测试报告列表页面，点击分享按钮分享测试报告。

> 说明
>
> 测试报告必须上传云端后才能分享。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/EMUD7hVJTpiPB-3hn_WEaw/zh-cn_image_0000002382174845.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=35652CC727FC5EE7C1C5BAC48DA09D8AE9295558BD601C4DF8AD797A951E3970)

您可以通过复制网址链接或扫描二维码图片，在浏览器打开，查看其他用户分享的测试报告。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/WwbKE1jQSEqnLabWEtQHZQ/zh-cn_image_0000002348454416.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EE2C20C423F2133DBDA259891DF4AF7EE7E9A312658E51ACC16B7D53BA937BE)

## 解析性能数据

### 概览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/URIwNFIhRSGm2w7eNtEI2g/zh-cn_image_0000002382174841.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E52FE55F0C1347443984BEB46ABB90B407BA39B875580C0B12A8004290A6B189)

|数据指标|单位|含义|说明|
|:----------------|:--|:---------------------------------------|:-----------|
|归一化电流|mA|3.8V电压下的电流使用情况。|-|
|cpu温度|℃|采集过程中cpu温度的平均值。|数值越低越好。|
|整机温度|℃|采集过程中设备温度的平均值。|数值越低越好。|
|平均帧率|FPS|游戏画面在采集过程中平均每秒显示的帧数。|建议尽量达到屏幕刷新率。|
|屏幕刷新率|Hz|游戏画面在测试过程中采集的刷新次数范围。|-|
|抖动率|-|帧率变化的百分比。|数值越低越好。|
|卡顿次数（小卡顿/中卡顿/大卡顿）|次/h|平均每小时内出现的卡顿次数。（卡顿次数=小卡顿数+2*中卡顿数+3*大卡顿数。）|数值越低越好。|
|GPU使用率|-|GPU的使用率。|-|
|GPU频率|MHz|GPU的工作频率。|-|
|DDR频率|FPS|DDR内存的工作频率。|-|
|CPU 小核|MHz|CPU小核的平均工作频率。|数值越低越好。|
|CPU 中核|MHz|CPU中核的平均工作频率。|数值越低越好。|
|CPU 大核|MHz|CPU大核的平均工作频率。|数值越低越好。|
|平均内存|MB|使用的平均内存空间。若未采集内存数据项，将固定展示"-1"。|-|
|电量使用|-|开始采集到结束采集电量差，显示百分比。|-|
|累计上行|KB|上传带宽累计之和。|-|
|累计下行|KB|下载带宽累计之和。|-|

### 性能

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/N_YAfMGPTVWCt-uE-JLkQQ/zh-cn_image_0000002382174853.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F46EDA2D9E5FF5FD251DF9F04EC0BC8B25D17F4ECDF68D453D6F6E2D98DF49B)

|数据指标|单位|含义|说明|
|:----------|:---|:-------------------|:------|
|fps|Hz|每秒游戏画面最大的刷新次数。|-|
|refreshRate|Hz|游戏画面在测试过程中采集的刷新次数范围。|-|
|丢帧|FPS|测试期间各丢帧个数对应的次数与占比。|数值越低越好。|
|上行带宽|kbps|游戏上传带宽。|-|
|下行带宽|kbps|游戏下载带宽。|-|

### 负载

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/ABqMlC6-Rgevd7Lw0epfIQ/zh-cn_image_0000002382055133.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEC6A138303A04D67D7CF22C3F58744D086E7979942A4083C55600AACB7696DA)

|数据指标|单位|含义|
|:------------|:--|:-------|
|CPU Frequency|MHz|CPU频率。|
|CPU Load|-|CPU负载占比。|
|GPU Load|-|GPU负载占比。|
|GPU Frequency|MHz|GPU频率。|
|DDR Frequency|MHz|DDR频率。|

### 内存

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/VlWXHNY6SvmPBHJ3K8PC5A/zh-cn_image_0000002348294636.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=54CDE98AAE74D995E464D28DF7A45A8E1B4F1307052C8EBDC5A7D53763AE366E)

|数据指标|单位|含义|
|:------------|:-|:-----------|
|pss|KB|应用实际使用的物理内存。|
|mem_avaliable|KB|整机可用内存。|
|mem_free|KB|整机空闲内存。|

### 功耗

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/94y3V7vITG2X6GsB8PFCtg/zh-cn_image_0000002348294656.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=160F3C0E575559B7C6B3471D020A764E84E5FB95BF57CD18ECE46DA4ED5A9F1D)

|数据指标|单位|含义|
|:----|:-|:--------------------------------|
|归一化电流|mA|有效时间内的归一化电流（电压*电流/3.8）的绝对值之和除以时间。|
|最大电流|mA|有效时间内电流的最大值。|
|平均电压|V|有效时间内电压的平均值。|
|平均功率|mW|电流*电压。|

### 热

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/ofsu6qAcRT6xzypeF4vzaw/zh-cn_image_0000002348454408.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC2FDA395BD4A608B75649BC0895AF52AE944D8ABFE5B49EB26BE29D9B15D793)

|数据指标|单位|含义|说明|
|:-------------|:-|:----------------|:----|
|ShellFrontTemp|℃|采集过程中手机前壳的温度。|越低越好。|
|socThermalTemp|℃|采集过程中系统芯片温度的波动情况。|越低越好。|
|BatteryTemp|℃|采集过程中电池温度的波动情况。|越低越好。|
|ShellFrameTemp|℃|采集过程中手机壳的温度。|越低越好。|
|ShellBackTemp|℃|采集过程中手机后壳的温度。|越低越好。|
|GPUTemp|℃|GPU温度的波动情况。|越低越好。|

## 支持命令行形式调用Device

HiSmartPerf-Device 支持下载单独的安装包，您可以通过命令行形式调用Device，集成到自身的游戏性能看护流水线。

### 获取游戏信息

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"开发者管理 > ID、证书和Profile > 项目管理"，在项目列表中找到需要获取游戏参数的游戏所在的项目。
2. 在"项目管理"页面下记录**Client ID、Client Secret** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/m4zanHhbRYWJycsVqruz3Q/zh-cn_image_0000002766184066.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B62186D2AE2DE8AF60BF2461CC9398E6FC5FF93E7D6AD3EF529802D49CB09040)

### 操作步骤

1. [下载HiSmartPerf-Device](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-download-0000002321404201)
2. （可选）安装 HiSmartPerf-Device

   输入以下命令在电脑端安装 HiSmartPerf-Device hap 包。

   ```screen
   hdc -t [connect-key] install [hap文件名]
   ```

3. 连接手机设备
   * USB 连接 参考[手机设备如何成功连接电脑](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-faq-0000002286844742#section935516916145)连接工具和手机。

   * Wi-Fi 连接 说明
     >
     > 确保手机和电脑必须处于同一 Wi-Fi 下。
     1. 打开手机的"设置"应用，进入"关于手机"页面。
     2. 快速、连续、多次点击"软件版本"，直到提示"您正处于开发者模式！"或"您已处于开发者模式，无需进行此操作"，表示您已进入当前手机设备的开发者模式。
     3. 在"开发者选项"页面点击"无线调试"，查看IP地址和端口。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/4xaNXR1WTHW8lTPyyqGnkg/zh-cn_image_0000002382174833.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B26E1639192819D8B36BF5DF58116846127378EF070DA7BC68D4C52BE52C4B8)

     4. 在电脑端执行以下命令

        ```screen
        hdc tconn ip:port
        ```

4. 确认手机设备已连接

   在电脑端执行以下命令查询已连接的设备列表信息，确保目标设备已连接。

   ```screen
   hdc list targets -v
   ```

5. 调用 python 脚本

### python 脚本说明

1. 初始化 说明
   >
   > 需联网操作。
   * 参数

     |参数|必填（M）/选填（O）|说明|
     |:-----------|:----------|:----------------------------------------------|
     |taskName|M|任务名。固定填init。|
     |clientId|M|客户端ID。具体获取参见[获取游戏信息](#section989492554518)。|
     |clientSecret|M|客户端Secret。具体获取参见[获取游戏信息](#section989492554518)。|
     |connectkey|O|目标设备的标识符。连接多个设备时，需指定该参数。|

   * 示例代码（以windows 批处理为例）

     ```screen
     @REM 初始化
     set clientId=********
     set clientSecret=*********
     python %~dp0AutoTest.py init %clientId% %clientSecret%
     ```

   * 回调显示 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/WULis0kfR8Gg3EB-cwnTtg/zh-cn_image_0000002382055137.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=01D4BC2F863539A26B0089BD520A7E6EEF3483E3C8A8EDF5AECC66CF1167DCDF)

2. 开始采集
   * 参数

     |参数|必填（M）/选填（O）|说明|
     |:---------|:----------|:--------------------------|
     |taskName|M|任务名。固定填start。|
     |bundleName|M|待测试游戏的包名。|
     |testname|O|自定义保存的报告名称，报告名称不能包含中文和特殊字符。|
     |connectkey|O|目标设备的标识符。|

   * 示例代码（以windows 批处理为例）

     ```screen
     @REM 开始采集
     set bundleName=**********
     python %~dp0AutoTest.py start %bundleName%
     ```

   * 回调显示 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/yGnEcX2FTHmc5Nr5CsMd0Q/zh-cn_image_0000002382055145.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=34075A8CF8ADF84150FDB9AC9A7A85655CC2289464BAF38CDBF51FAFD2AB2FEC)

3. 结束采集
   * 参数

     |参数|必填（M）/选填（O）|说明|
     |:----------|:----------|:-----------|
     |taskName|M|任务名。固定填stop。|
     |reportPath|M|报告保存的目录。|
     |connect-key|O|目标设备的标识符。|

   * 示例代码（以windows 批处理为例）

     ```screen
     @REM 采集停止
     set savePath=reports
     python %~dp0AutoTest.py stop %savePath%
     ```

   * 回调显示 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Ye-hiZ1wSF6Z4-LCSWVjwg/zh-cn_image_0000002348454412.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=93287F49105231FE1BDE25B1C816412414846C841DB5375EC38B24331768CBE7)

