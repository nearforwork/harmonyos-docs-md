# 运维分析

DevEco Studio支持对已发布上架的应用在使用过程中出现的崩溃、应用冻屏、OOM、资源泄漏等问题进行定位分析，以及查看崩溃、卡顿、丢帧、能耗等异常问题的趋势和分布情况。

## 使用约束

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 页面布局

在DevEco Studio菜单栏点击**View > Tool Windows > Operation Analyzer**，进入运维服务页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/jouCaI_5S6S-X4TIYhND4w/zh-cn_image_0000002821743765.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F3AACBC1F79D7ED4781DCBD06BEF1FADC1E78D82AA72A67513ACBBA207D6AC0)

点击**Add account**按钮，登录华为账号并授权后，可以查看当前账号下应用异常情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/YrzVnolvSua3ScOFRbLWmQ/zh-cn_image_0000002821743737.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=8283FEE22A5AF1510AB68D31F8ED43B7AC745789569F57DABACE188D8286CC43)

当前页面共分为两个部分。页面左侧为菜单栏，右侧为数据内容展示区：

1. 菜单栏：
   1. 1号区域：可选择当前账号下存在的应用。
   2. 2号区域：Reports区域展示Crash，OOM，APP Freeze，Resource Leak数据详情，用于定位具体问题。
   3. 3号区域：Metrics区域展示Crash，Frame Loss，Launch，Battery Usage异常数据的变化趋势**。**
2. 内容展示区顶部可选择配置项包含：
   1. 时间：通过时间维度过滤当天到最近一个月的异常情况和数据。
   2. 应用版本：当前存在异常数据的应用版本。
   3. 系统版本：当前存在异常数据的系统版本。
   4. 设备类型：展示当前应用支持的设备类型。
   5. 手机型号：当前存在异常数据的手机型号。
   6. 发布类型：当前系统的发布类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/TOOaUyiTRaqeludVOlfEpg/zh-cn_image_0000002821823743.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=0669E58B77C68059FA54B6EB3226332FC91998E1131900C798C8A23DF9641D09)

## Reports

### Crash分析

**26.0.0及以上版本**

展示崩溃详情。Stack Info页签展示崩溃的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。Context Data页签展示崩溃的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示崩溃问题列表。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个崩溃事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看崩溃发生的分布情况，下半部分显示该崩溃事件的可能原因和最佳实践链接。
* 7号区域：展示崩溃事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/hG_PlYZqROCIn2VRxeeNCg/zh-cn_image_0000002821743769.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=118B76617838EBEA8BB7C5CF41BED7639898E8D96996F8FC597B5F80AD1561B8)

* **Stack Info** ：展示崩溃的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。
  * **Raw Stack** ：展示崩溃的原始堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/hepAGL7BQNu4jXsVI83o6w/zh-cn_image_0000002792863826.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=7943D2E685A639A3B715966495C90667073C354B90A2D9D7714E926CBC9A24D6)
  * **Symbolicated Stack** ：展示还原后的堆栈信息，堆栈还原需要先关联本地符号表或将符号表上传到云端进行解析，上传后符号表信息会在**Symbol Table** 页签中显示。关联本地符号表或上传到云端成功解析还原后，如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/_457KI9VS36xmlXiugm_Vg/zh-cn_image_0000002793023796.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EBA4690040AF7DFA4C7101C6B1B0115CCF92B05FFB764D12B4350F03477509C)

    堆栈还原后，点击右上角的**Select related project**，关联堆栈对应的工程，即可通过堆栈中的超链接跳转到对应的源码。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/WcGfcFQqTKm-_7ZClEE3FA/zh-cn_image_0000002792863836.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2EF0D11C06216FC249922867E1E76C5DA5B00CA249483D3EFB490758C0C99FF)
* **Context Data** ：崩溃的现场数据，展示栈地址空间、寄存器信息、FD信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/alRq0eNYRRKnP50KEHM6iQ/zh-cn_image_0000002821823753.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0D477828B741F5BFE5DDAA274038C0875F2E5E5CE6D0B015A6376CEE5E8EE27)
* **Symbol Table** ：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/UmjGSKknSaaZBkaJ-GEFAQ/zh-cn_image_0000002821743767.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FCEDC82842030DA30AD22C63B2F1F919C363F7717C17B21818F194D4953FB64)

**26.0.0以下版本**

展示崩溃详情。Stack页签支持混淆的代码还原，并可跳转到具体的代码行查找问题。System load页签展示崩溃的CPU和内存信息。FaultLog页签展示崩溃的故障日志信息，添加符号表后支持还原日志的堆栈。

* 1号区域：展示崩溃问题列表。
* 2号区域：通过tab切换展示堆栈、系统内存的具体信息、故障日志信息。
* 3号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 4号区域：符号表配置按钮。点击按钮将当前选中的堆栈还原为原始代码，选中带有路径的代码行，然后可以点击最右侧的**Open in project**按钮跳转到应用中问题所在位置。
* 5号区域：展示当前设备信息。
* 6号区域：可以切换不同设备型号及时间段查看崩溃发生的分布情况。
* 7号区域：展示崩溃日志的CPU以及内存信息。该功能从DevEco Studio 5.1.0 Release版本开始支持。
* 8号区域：展示故障日志的所有信息。支持[上传符号表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section4486164416341)后将现有堆栈信息还原为源码的堆栈。该功能从DevEco Studio 5.1.0 Release版本开始支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/Rqs1HA8rSo6EOJxQNKCXFA/zh-cn_image_0000002792863846.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B68174734FFF4B4018A70F053DFD6B5C9C6AE7C0BB8232A85BF960D6E5BDF082)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/ZS-NV8CRTnWy0dlaX1d5kQ/zh-cn_image_0000002793023798.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7464E2C8F8FDC0B77545876714E11D2B8A14C0F723253150DD356C0839148F4)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/O5_AXFJpTX6r6MZrbQGb1w/zh-cn_image_0000002821743755.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=631E2DD86EA6ACCF4F3690C120F3D3F5FF5D709818C77C89BE3FF71467440E31)

### OOM分析

从26.0.0版本开始新增OOM，展示内存溢出详情。Stack Info页签展示内存溢出的堆栈日志信息，支持堆栈还原，并可跳转到具体的代码行查找问题。Context Data页签展示内存溢出的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示内存泄漏问题列表。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个内存泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看内存溢出发生的分布情况，下半部分显示该内存溢出事件的可能原因。
* 7号区域：展示内存泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/EuP-nvWaTweLgRw2qOkF0Q/zh-cn_image_0000002792863842.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA88A23E1FE0ABAEBA865634BF0FD1756344CD727161DDAE2F8144F902FB30CA)

* **Stack Info** ：展示内存泄漏事件的堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。支持堆栈还原，并可跳转到具体的代码行查找问题，具体操作方式请参考[Crash堆栈还原](#li37692225178)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/wNu7nCGTSDyQx9o9KdEVZw/zh-cn_image_0000002821743761.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=D883682AFC19938455D47C438B3FF9ED2804B29DF87256ED7173CAE75AF93ECD)


* **Context Data** ：内存溢出的现场数据，展示页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/kKar2QP-QTS-zul7TzlHyw/zh-cn_image_0000002793023816.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=055E80A7A2836FF5AFF188DD82FC695C29FE2CD01136AA439662BE425686E3B2)
* **Symbol Table** ：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/dGbrN0TSQD-KSKp6VCiC_g/zh-cn_image_0000002792863866.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=0537B8BAADC0D6431F706D0B376BD7D2FB0010258A8D54157D6D80EAA66D3B72)

### APP Freeze分析

从26.0.0版本开始新增APP Freeze，展示应用冻屏详情。Evidence Chain页签展示应用冻屏的证据链信息，包括3s和6s的主线程堆栈信息。Context Data页签展示应用冻屏的现场数据。Sampled Stack Logs页签展示采样栈的原始和还原堆栈。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示应用冻屏问题列表，支持按功能列表和耗时函数筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、故障指纹、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过故障指纹搜索具体的某个应用冻屏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看应用冻屏发生的分布情况，下半部分显示该应用冻屏事件的可能原因。
* 7号区域：展示应用冻屏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/5PiolD4RTwms4dVy0qKsaA/zh-cn_image_0000002821743731.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D914C375904A4977B2B0A975E878B5E7EA50CAD4D2FA1529CDC843DD1849436)

不同的冻屏类型对应的详情页存在差异，此处以THREAD_BLOCK_6S为例。

* **Evidence Chain** ：展示该应用冻屏事件的证据链信息，包括3s和6s的主线程堆栈信息，其中蓝色圆点代表系统栈，绿色圆点代表应用栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/qXHeEsFmSUqWfnPKLFlKew/zh-cn_image_0000002821823763.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=944939BE0C05877CD7348D5D1F2DB4F517D6CB3D0412AC54FE08E156CF8D0571)
* **Context Data** ：展示该应用冻屏事件的现场数据信息，包括堆栈信息（原始堆栈和还原堆栈，堆栈还原方法请参考[Crash堆栈还原](#li37692225178)）、CPU信息、内存信息、热档位信息、页面跟踪信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/BiwJHB0eTg-RasqU5VaC7w/zh-cn_image_0000002792863852.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=0456DD2643C4BA8774DC361BF8E5C5786DDF6E37F0D6C7A9BC463C405F9DC1DA)
* **Sampled Stack Logs** ：展示该应用冻屏事件的采样栈日志信息，包括原始堆栈和还原堆栈。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/rJA6CF6NSLGxXPvV6KT-bQ/zh-cn_image_0000002821823739.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=D62D91039E52F282D4118E42532AB0AB531F5A023F85B3E09EC0752332E42C2D)
* **Symbol Table** ：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/zfVDxjRvTxC5z1YoE8i4sA/zh-cn_image_0000002792863864.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=72BE28D14B5F80A9F1E4E8A2C8BB7C5A04F2A3652CF70821EAE62749AA009A5F)

### Resource Leak分析

从26.0.0版本开始新增Resource Leak，展示资源泄漏详情。Evidence Chain页签展示资源泄漏的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。Context Data页签展示资源泄漏的现场数据。Symbol Table页签支持上传符号表到云端和关联本地符号表。

* 1号区域：展示资源泄漏问题列表，支持按Top问题和ArkTS泄漏对象聚合筛选排序。
* 2号区域：从上到下，从左到右依次显示问题特征id、灰度任务id、设备型号、系统版本、事件发生时间、应用版本号、构建号。
* 3号区域：可以通过灰度任务id搜索具体的某个资源泄漏事件。
* 4号区域：点击可以关闭该问题，关闭后按钮置灰，但是该问题不会删除。
* 5号区域：当前选中的问题有多个不同的异常点，通过分页切换具体定位**。**
* 6号区域：上半部分可以通过切换应用版本/设备型号/系统版本来查看资源泄漏发生的分布情况，下半部分显示该资源泄漏事件的可能原因。
* 7号区域：展示资源泄漏事件详情页，请查看下文说明。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/3lz5ZcURQJadJ895Bm498w/zh-cn_image_0000002792863854.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCC3C69039F89A994DBF4C016A33945E6EDE871E5C4ADDF34FD64E4E047E3296)

不同的泄漏类型对应的详情页存在差异，此处以RSS_LEAK为例。

* **Evidence Chain** ：展示该资源泄漏事件的证据链信息，包括主泄漏堆块和次泄漏堆块，每个泄漏堆块下又包含主泄漏方法和次泄漏方法。每个泄漏方法下会显示堆栈分配详情、堆栈树分配、火焰树、原始/还原堆栈。

  堆栈分配详情：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/eitUE33YQGKsl6yKPHhfgQ/zh-cn_image_0000002793023790.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=237B3EDD8DA4A89E04CB49EF6E73CB1370923C246491A33869358B9D1C512423)

  堆栈树分配：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/mGI7hv_DS5mDdCRTXmb1Cw/zh-cn_image_0000002793023802.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=F261D1E37F704361277DC6063F3FB94D54E447B4E168FE5D34BF63A9617F7985)

  火焰树：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/xj5dAbYFTNCNIpMeaJz3bw/zh-cn_image_0000002793023814.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBCEBA1080D1A843ACA1860C42F14421CB034F4C238295C170AC93885421D49D)

  原始/还原堆栈（堆栈还原方法请参考[Crash堆栈还原](#li37692225178)）：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/o_8KlNI4TQ643-0l3XOhYw/zh-cn_image_0000002792863832.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9DD66183EE5215E29F90228C38ADB9539B0FF3D71DED00B9F8AECAC7A075269)
* **Context Data** ：展示该资源泄漏事件的现场数据信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/iuCDmRMERvCpZiYzxYAYfw/zh-cn_image_0000002792863862.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F614E79C5876F8C73CE6EA264E6EC30947AB522C0A77C153A925A781B20BC7D)
* **Symbol Table** ：展示云端的符号表和本地关联的符号表信息，此处也支持上传符号表到云端和关联本地符号表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/VKyiHROuTO6m-JJIH0OEmw/zh-cn_image_0000002821823749.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=43CBFBE64BE5CA5E232954B99B5AA281126974D9E9F36E662D5FA9F90774F742)

## Metrics

### Crash分析

展示应用崩溃次数和崩溃率情况。

1号区域：通过tab页签可切换All，JsError（JavaScript崩溃错误），CppCrash（C++崩溃错误），OOM（内存导致的崩溃），ProcessKill（系统被强制终止），查看不同维度的崩溃次数、崩溃率进行分析。

2号区域：通过柱状图展示不同维度在所有的崩溃异常中的占比。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/gvl1FJncTxOkINWY7ko_Gg/zh-cn_image_0000002821823737.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2726D373F92241EB9469D5DCFC1B5AFC623B0A16A95C7D12BC197659109142A)
> 说明
>
> ProcessKill将通过柱状图和饼图联动，点击柱状图，通过饼图展示具体某个时间段的ProcessKill的类型分布。

### Frame Loss分析

对连续丢帧情况进行多维度统计，便于快速定位问题所在位置。

1号区域：丢帧总览是统计最大维度的连续丢帧率。

* <6：连续低于6帧的丢帧率。
* 6-15：连续大于6帧，小于15帧的丢帧率。
* >15：连续大于15帧的连续丢帧率。

2号区域：按照Page，Scenes两个维度展示丢帧异常率TOP N的页面或者场景。点击饼图上的某个区域，将展示具体页面或者场景的连续丢帧率情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/gIPPV89mQEyQuQmFNW_iwQ/zh-cn_image_0000002793023808.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BE5255D6391E559B6138E373C1673B9C232F3219F025871C64A12B3F4024AD4)

### Launch分析

统计设备启动在不同维度的情况，帮助分析异常问题的分布情况。

1号区域：通过页签可切换查看启动整体耗时（All）、冷启动（Cold Launch）耗时、热启动（Hot Launch）耗时。

2号区域：通过折线图形式展示整体耗时趋势。以下图为例：

* AVG表示当前时间节点下各启动阶段的平均耗时。
* P50表示当前时间节点下，50%的启动阶段耗时低于纵坐标显示的579ms。
* P75表示当前时间节点下，75%的启动阶段耗时低于纵坐标显示的582ms。
* P90表示当前时间节点下，90%的启动阶段耗时低于纵坐标显示的585ms。
* P99表示当前时间节点下，99%的启动阶段耗时低于纵坐标显示的585ms。

柱状图展示耗时异常的上报量（Reported Quantity）。

3号区域：展示各启动阶段的耗时，通过点击阶段名可查看各时间段具体耗时情况。

4号区域：展示启动当前阶段在不同时间段的耗时趋势。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/_YI0mAmWQTG1lV-4lbOw5g/zh-cn_image_0000002793023810.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=517B1B30DED63D261E231EFDBE1344AFFBED9332F928C520AB09DB98E0A8D4F9)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/RV9aHjeWQp2jYQ0few3ycQ/zh-cn_image_0000002821823767.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=F525D9A0EB3F5DC76BE1A8F7FACD2EA616FA448E4BB8D2D5F80A7CCE195C84C3)

### Battery Usage分析

用于统计设备的总能耗以及前后台的能耗和耗电时长。

1号区域：能耗概览。通过折线图展示总能耗，前台能耗，后台能耗。

2号区域：展示前台能耗和耗电时长随Top 5设备器件分布情况。

3号区域：展示后台能耗和耗电时长随Top 5设备器件分布情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/35sdTpPgRFe9WpoeayngJg/zh-cn_image_0000002793023806.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=2990150FB47F2B83C731A13D6039E12CB318632D4B8603F7E6ED0E1060ABB500)

