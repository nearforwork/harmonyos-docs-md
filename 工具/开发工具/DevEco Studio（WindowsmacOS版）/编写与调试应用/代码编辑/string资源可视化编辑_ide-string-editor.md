# string资源可视化编辑

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh_CN/element/string.json、resources/en_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/VrahZvpMQzyn3MWBcGHUrg/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F30CD371BE030FA695AAB7213B2818A14919E1D1B2D615446B97288375F25E)

2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa_ET-wearable列）为限定词目录的资源值。

   > 说明
   >
   > 限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/_g61d07OTjmdu8iYvSaxEw/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7B806838CAB15EA3C354E405E182E1F54D27613A4663661F7953D1440F99CA5 "单击放大")

3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。

   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/LOH5-HRqQV2uoSeKpgU_xw/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=17E8CB7CE309BFB45E3ED8D7891C17391D4D21D6CDD9FE5C07F4AFE3CA8E5FA3) 按钮，打开新建string资源向导，填写**Name** （资源名称）和**Value** （资源值），选择**Resource folder** （资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/_EDq02WcTjqF-3Unk_pNOA/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9F914B3137159D984AABAB16189AA447FAE1FF2351FCB32B57FAAED742528C8)
   * **新建** **限定词目录** **资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/pZmxKVagTjS-9o0cMkti9g/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2583891D91B3AB9782AF79524F310D8DEB5955157DF6A24BC6CD5AD146221B6E)按钮，打开新建Qualifier向导，选择**Source set** （资源目录路径），在**Available qualifiers** 下选择[限定词](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/resource-categories-and-access#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/K4tPJbH1TzmPJYPwECJUGQ/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=45E96C1C18D8B717E5C958B5D2F164E946CFC36D0EB126B15CAEFDCFC4CB0047)
   * **筛选限定词资源** **目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/wq9pZ_e9QfeJU_ni7UjPRA/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=6053FECC2C6A6D4FD5F84F0B9979D1E826E990EEE503E13B7FC21134769799D3)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/myFkPx9BRcSWMt9wZN7iHw/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BEB41D91CFBF401C22AD0FB1EBC9BCC699B0587993C51FB967B7F7C0640E9E7)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。
     * Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     * Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     * 单击：取消多行选择，切换为单选单元格模式。 说明
       >
       > 点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/FT-SBoUlQlCZBrimKggLtw/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAEB5798A9D46BDCB45FC2DAE6F44990CCA80BC7CFFA86C0C1A6F42C54D3E145)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/cYHc18lWQWGlExLwkz6OQw/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=74BF307D4843C1D3CFCEE9073211F0E2F788CF62B7243E97CE3845449E7AA4D6)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/HemYrjv9SlOj3slEGq5IZg/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=097A90C1C0A149665C6727389E87665DC6B0D70C8C0129F4A629A7CEDD66AC74)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/3fX_HxYXTNa9eZYEoxLkow/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F839B78262012072B82356A8668C9B6617B7ED871493E18C300D91B1B1292D40)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：
     * Cancel：取消粘贴。
     * Ignore：只创建无冲突项，跳过同名资源。
     * Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/8UsJJ-O5RxqrShylVqGEBg/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ABBE1D4F73947F902E715F33B817C54802E02162A24D8169DBE7CC16CAEDC72)
   * **跳转至** **string.json源文件** **和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/C4KHLBGdRLqp8giD3s4hXw/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=0445878B94F6A64A4ED1C048C6E11CD793FE18FB8B19F030032E6EF6C7867C60)
   * **删除** **资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/NEqZCcRqRCiLUiWiPV5bFg/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=15D7997189FB637F2A81082A831A0373CA3E430ECE65BA2F58C20AA92063FAE6)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/emtvMgNZRrKgfyRIoTJH4A/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=5441A0A9AAFED8F1C656945CB35BC42E31A05BC62664443F8010F28C780512B8)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/uNwh01TrSnSjj-LCwGJ5sA/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=71363EC6D48C7B79410C7C58D01CD3CB972C82CD94C51FDD3AC4F83AC71C17E9)

