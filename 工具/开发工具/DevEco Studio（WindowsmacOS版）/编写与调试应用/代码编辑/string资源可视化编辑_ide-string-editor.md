# string资源可视化编辑

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh_CN/element/string.json、resources/en_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/YDYckS9sQQaBC4mZFFwF8Q/zh-cn_image_0000002810591952.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A835561D682BA01B27D6AD4B41D5598A67D94D5AE6BACEB70CF3F4AE2AA340B7)

2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa_ET-wearable列）为限定词目录的资源值。

   > 说明
   >
   > 限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/IgrG_wZwQK26MKsz3_QVdA/zh-cn_image_0000002838591859.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F4161B4F611E265FD3B022B0BC54C2997C4FF1D0CFBFB7AC6E4DF80944400A9 "单击放大")

3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。

   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/7EcF2I5eS-CsSnjd0AM0Nw/zh-cn_image_0000002810431958.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=804980729636D79A0780F5141E28F9BC837A889D141B89820C28A4FC7D93AB2C) 按钮，打开新建string资源向导，填写**Name** （资源名称）和**Value** （资源值），选择**Resource folder** （资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/_Q3xc_g0QMehxcxdIsImtQ/zh-cn_image_0000002838591861.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=61A898E7D930DCB22EA7B689CFEE19AED7CFDFF4803B50E1D96676D11A54C3C1)
   * **新建** **限定词目录** **资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/Mt8HxMvnTnS0dHTKyECB4Q/zh-cn_image_0000002838711879.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=21CDC5C2068F98302809F34BB403CFBA6A4E640126DF3004490D6A4FBD6A63CF)按钮，打开新建Qualifier向导，选择**Source set** （资源目录路径），在**Available qualifiers** 下选择[限定词](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/resource-categories-and-access#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/mFP4CUUzSHK3m4iDs9tetw/zh-cn_image_0000002810591946.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A363DB83B9E5C3DF5E51BF9E5DA7BC1E1E9AC8684E7CCC06A7D09160C908F4DB)
   * **筛选限定词资源** **目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/nrIIYKPVQXOAOwRuXviodQ/zh-cn_image_0000002810591948.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4295167D2F5FE36D26FF4F5C1751CE14E2E6D4F0A0F7B4D05F7429546A4F63B1)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/2h9XkCI-S-WXpkKmPEaV9g/zh-cn_image_0000002810431944.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3BF7DF8A45558A3B1C70966682B6628FBD7FBC414BF795B66B398FBF776195F)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。
     * Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     * Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     * 单击：取消多行选择，切换为单选单元格模式。 说明
       >
       > 点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/7AEA89QTToGxa4cbxSThsg/zh-cn_image_0000002810431946.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F841ADE34C04BC02B761CD617B9D4A38324D349AF8E609ABBD3EFC85DC02AA3)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Ba3nEFX5S4i8I7Hb7k4DNw/zh-cn_image_0000002838591875.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=8588EA2107C64490F7C4171413C1C4BEB6B25B1B2E6D15B13FCFAB27B8256EB1)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/6PMcAa9qRs--qd1cBw9c8Q/zh-cn_image_0000002810591954.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E42D69912FDF979E2D98A82870BF82FC56736A5D715BAF1E824F698B84E6B51C)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/iA2OojcWTuWrsq75djhs4g/zh-cn_image_0000002838711885.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BD71BAA954749384F0EB68B8F53BB21BE9D815D74DD44FE0DBFB9A4C58AB9A3)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：
     * Cancel：取消粘贴。
     * Ignore：只创建无冲突项，跳过同名资源。
     * Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/5tsAGXcDTrmN6eZhk3QeCg/zh-cn_image_0000002838591873.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1E88F285A049C22564C810A662D0C27EB8D8F3E8020EEE766C3961F976AD0F4)
   * **跳转至** **string.json源文件** **和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/dV5hAle3RoGcuXKluHrGWg/zh-cn_image_0000002838711883.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=41DA3AADC97EE6E5242866B6AAAE88E8CEC18962C21529C57FE86658A886FEAC)
   * **删除** **资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/HXeO_2azTfqnSLR0CTXdIA/zh-cn_image_0000002810431960.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=061EB318B0BD1B0F83D54922036309D9DE539493FB1042351BF65B4D61CBB3C8)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/Ioxdg0GtSfCJwXPgkrux_A/zh-cn_image_0000002838711881.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=343BC3E1D54BE802814D59F569E00A51F891365233FFFB12A68F0DCE87BDB522)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/cpyFRqAsSFaW2t0bBjkgSg/zh-cn_image_0000002810591950.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CA0B7B58E46D57655DD1465D53634A56D1B80E0E98C5CFF3FCC0B1959CA4D78)

