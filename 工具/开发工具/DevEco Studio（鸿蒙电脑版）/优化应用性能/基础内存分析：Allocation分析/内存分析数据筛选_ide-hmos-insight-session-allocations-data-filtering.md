# 内存分析数据筛选

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

## 通过内存状态筛选

在Allocation分析过程中，对Native Allocation泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在**Native Allocation** 泳道的**Statistics**区域左上方的下拉框中，可以选择过滤内存状态：

* **All Allocations**：详情区域展示当前框选时间段内的所有内存分配信息。
* **Created & Existing**：详情区域展示当前框选时间段内分配未释放的内存。
* **Created & Released**：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/RrRLZLTiS-WcycWCpFe-Ig/zh-cn_image_0000002827031257.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2B9769203EAAE616423671E7528256EAC390D46F9B0B2BE1B0F5467B234F7FC "单击放大")

## 通过统计方式筛选

在**Native Allocation** 泳道的**Statistics** 页签中，可以打开**Native Size**选择统计方式以过滤统计数据：

* **Native Size**：详情区域按照对象的原生内存进行展示。
* **Native Library**：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/JNSTg8lAQHuSq83vx1ntyQ/zh-cn_image_0000002798591364.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F8AF9EFE305D684240B9F0DFA049B79801A7668DE2DB5A43C178C382BBA84E5 "单击放大")

## 通过搜索筛选

在**Native Allocation** 泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/8yS1T6f8QTq12vaUZJJQgg/zh-cn_image_0000002798751284.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2E32AC2C47B9BBABCAFBAD2CAA106A83D3EBF9A27F65A8DC0E5B3E0E170C9DC)按钮可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/vnlgoSFTTgGIWIrOPhxYXw/zh-cn_image_0000002827191209.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EAC5D37A4B14E8DBA7C22E6E523DB3AB3218223D480976D7618BC6EF9515BCC "单击放大")

## 筛选内存分配堆栈

在Native Allocation泳道的Call Trees页签中，可以通过**Call Trees** 和**约束条件**选择框来筛选和过滤内存分配栈。

Call Trees选择框包含两种过滤条件：

* **按分配大小分离**：在内存分配栈完全相同的情况下，会按照每次分配栈申请的内存大小将栈分开；
* **隐藏系统堆栈**：隐藏内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/QHIp4tQqRFWYpFoC6-GNug/zh-cn_image_0000002827031261.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=382903096EA8E1DE48B36DC11FE029011C8051A7D890928C7E9052811BEABD88 "单击放大")

**约束条件**选择框也包含了两种过滤条件：

* **Count**：根据指定的内存申请次数过滤内存分配栈信息；
* **Bytes**：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/LC_MUjawT2WYfU7qBuGFvw/zh-cn_image_0000002798751282.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=9672E02D7B5F03AE630E7A0696FD9896AAA0CFE5AC373B1AEA177C927C4D8DD4 "单击放大")

在Call Trees页签的More区域，单击**Heaviest Stack**旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/ch7kKz7xRhiLGzqduMf1_w/zh-cn_image_0000002798591366.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=75D2F3F1148681F993287067835C57A8C256A2EF52552B0524CD41AFB7D04C08 "单击放大")

在Call Trees页签，可以通过右上角的**火焰图**切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/zxKCjp6oSY6Dy2yeONgz0Q/zh-cn_image_0000002798591368.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BFB870602446BD4235D70BF502ACB16E522D88758F8A653D0C043325B085C86 "单击放大")

