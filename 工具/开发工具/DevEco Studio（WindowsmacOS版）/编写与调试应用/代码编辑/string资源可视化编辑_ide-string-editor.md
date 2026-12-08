# string资源可视化编辑

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh_CN/element/string.json、resources/en_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/HPP62-YGQwebehF8dD-2gQ/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=73E7FA879CE1C0483D1D69C07CC0C620D6724DF606C06CC75B3E584269404165)

2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa_ET-wearable列）为限定词目录的资源值。

   > 说明
   >
   > 限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/tvZd-fd1TKOfQb1tXyGSTw/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=2154057C6FBD8DB7BEEAED09613BF2C067EE3DFA394EA20F52A3BF71AC0051A4 "单击放大")

3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。

   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/sfhvuPfKRqGZl4VOPkQ1hg/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=308C98EE811E54F47719A103BD0F1E48890AE37E70E1CADB53360236A84D185B) 按钮，打开新建string资源向导，填写**Name** （资源名称）和**Value** （资源值），选择**Resource folder** （资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/liLU4Nt2THaSec-NoEnLxw/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=8903C063D2199BC0CC27D801EA5DB99D61C3ED71950D74EF7891E21FF79CEFE5)
   * **新建** **限定词目录** **资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/Nx76-TvQTpy4qwE2QPmpsA/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A0DF9E229B7D1577CF398E973EEACB178F0BA30DCD5B5F34629DFDD93EAF3A8)按钮，打开新建Qualifier向导，选择**Source set** （资源目录路径），在**Available qualifiers** 下选择[限定词](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/resource-categories-and-access#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/i3XRqDv_Tk6oFondvtzeQQ/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=7346F875D4E297F258C3239E1D84B3D0B4CA084B561425E79EB9505CA38C05F3)
   * **筛选限定词资源** **目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/g5DMO9kTQg-dLJxRP4nBMA/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C7E00EC98461C0DD1D83924E07CC2DA382F72FAEEBD98A178328ADF1ED445BD)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/107MYAvzSG-_a8Ik-TZ3oA/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=F69BBB6C4938AF587D6737A61C5884EFE3A7860C9437DE23820D21A255991351)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。
     * Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     * Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     * 单击：取消多行选择，切换为单选单元格模式。 说明
       >
       > 点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/LCBBIHHDT5acSBZ7WxMpTg/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFE8E69B9C4789080092E5C6F5766343BB82D7FDA8E39521523884E6B66123F5)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/H8X0r6LdSNKiEp9msKQHVg/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD4D20F7A52F0A354CD5166E9D4282AF8052A1E436EBCDEAF2DAB62C0770D1E8)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/ZmS_AG5pQsKL1clbDdhCdQ/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=A781213F0CB322DADDF51ABD217150607B08F8880D9CED743811647C6F5EE7E4)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/YU0tPTv-TP-SebiHfnQg3Q/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB79B40F3647AAD643514E04BC113D5502DC8D90AF17CB8DB8B7AF058452E92)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：
     * Cancel：取消粘贴。
     * Ignore：只创建无冲突项，跳过同名资源。
     * Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/CyJk-53vRKKFKvu0lIU4Sg/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7FC04F1F5E78FE5770371A730A3547D26CABF7F80D1A7ABB5E7B861973FB15E)
   * **跳转至** **string.json源文件** **和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/zatI4kW4Ru6basdm1eKTfQ/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEFC9E009C7F6CBA71F46B1A7D1EA66C1D6BFFDB008D0F01A7AD34DF2DCF22AF)
   * **删除** **资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/JhNO7pcZQr2EYyC3zDKB0A/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FF52ADA1DB1CF873D8571FC16413939872FA95237C8E091DC1647BA00A4220D)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/kQi26V_GRxmK3qSFuufAzg/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C55546D8274E8D16FA3969AF04B6D3299DFAD7C076C8391F0BC2E9185B76FBE)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/5UqlnYcaRkizxoZrzp27mA/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1F05A275C8CCD7970669048BBE49AEA1FCB85EA89ECFCE07CCDB9DF2857663B)

