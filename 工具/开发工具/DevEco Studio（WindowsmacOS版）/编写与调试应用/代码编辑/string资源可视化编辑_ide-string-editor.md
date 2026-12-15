# string资源可视化编辑

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh_CN/element/string.json、resources/en_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/_l46Xl3pTnG-oO-zpdG5LA/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=1753BC9B1DE1E3102C2E2F9FD12FFE5F154ABD96EBBC9D6C6F32F5EAD7C21CC0)

2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa_ET-wearable列）为限定词目录的资源值。

   > 说明
   >
   > 限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/PpEtpa2aTkO99erLRdMH3w/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B026A099BA7F7632DB20A6D4E9455AB72E4F0171FB942FE9D28F13C54CA24F62 "单击放大")

3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。

   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/DMadPmyCSyOW4Sl_7O_wlA/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=24DB0D10B5FD7A70A3497ADA1303B71DA7E5422081A822E74D32E85503E4CD23) 按钮，打开新建string资源向导，填写**Name** （资源名称）和**Value** （资源值），选择**Resource folder** （资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/3ibIUObqTemysUElReNWsw/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=602282AA1D6D57E500D3AF56C9A1562B90A3FD2DC031C70C1138C96707C85816)
   * **新建** **限定词目录** **资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/RnJrzecxQvCQ1_Mpn-sr0Q/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=B351CF2190CD4367C0DAC250770CE3DE8AC2BC6AA4A2F8D514D9E721EA2B37DB)按钮，打开新建Qualifier向导，选择**Source set** （资源目录路径），在**Available qualifiers** 下选择[限定词](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/resource-categories-and-access#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/-67hTIUfQteRdNvJe69GyQ/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FE85B3EC469FFDC3515E1A0B2DE8C9499A17DF4B5A3519BBE02935FAD6C4DE8)
   * **筛选限定词资源** **目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/EwHbnmNJR1CBccYkuA1YoQ/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=60ACDD7A365BF89A2A53FF960A8DC151CE25E871706B15A9B39BE1E874FFCE71)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/q0oWI92-Rp69eoTj0G2pVw/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=70FA0F7B47B60CC33A8687784409A57A81DFA6F99C9A5D707E2BC73F08725F39)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。
     * Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     * Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     * 单击：取消多行选择，切换为单选单元格模式。 说明
       >
       > 点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/uHYOktjTSMS0bpiU3r6opg/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=0537F62BC08C79807B334FD80831EBFE6829AD5B0A37BDABA7DA80DC81B661F8)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Y_kl64MjQfWc5IpnbHWffA/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB32286B586BAFEA517BE709E7903A8DBFCBD89D290E6D88DCE646111DEDF0A8)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/37IDwPVrS_mhGfSdhWtHwA/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FA225BB0B81ABDED3B8F1E052FDFB7F19BBCBBD2F32A11382FECC2F770594D7)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/dhhwT6o9S5uCXT3nWUmRXg/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E6156B975CB52D632E7C36C3329027980751D1B3E71719192186F9BBA3B4247)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：
     * Cancel：取消粘贴。
     * Ignore：只创建无冲突项，跳过同名资源。
     * Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/FHnR2p6VQTisHTaY14YLNw/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=51EA3479B526323C203F1C14367BC794982640613A161621F607C144A78A42B1)
   * **跳转至** **string.json源文件** **和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/PLCa1uZ6TmaqPXHr7kf7Gw/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FE845A9DF431831A955582DFC76B2DE15F478D54292CF2102765FA0C7EE3F8B)
   * **删除** **资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/qJARShu9SBamY20EyCnMTw/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CAC17C2AFE97498ED420FFF2DCA47508CAD86B8323CC38B68D98686262A7785)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Hh2c0X5nQwCztpiaTcqPmw/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDF496304381EC1D71AE841D2ECEA1FCDB2F65E834EAD36D3759F16C891B6436)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/Hf1tjT02QJSbE7WOpckULw/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FC33F5ED81EAACF71327AAA0FCF629758B821B250681BE0D4F44D3705DBA67D)

