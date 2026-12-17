# string资源可视化编辑

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh_CN/element/string.json、resources/en_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/abggQhYBTNi-TNDBOH0few/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F5DA04AF2CE0D1823240562124FDC583EA2975CB4C39EAE8EC9C374264D6915)

2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa_ET-wearable列）为限定词目录的资源值。

   > 说明
   >
   > 限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/IkaODw2BQcWfNn5tt08MRg/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B51653E57C4588614C9691BBF7E76561150D2123EF9D685BF1C9E7BF72F88E9 "单击放大")

3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。

   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/sLe97jceQyuqaGHXecBOaA/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=95EFD35EB4C3412CBEAC8F68ADED825852527996D8274D95EACA858E8E3FF561) 按钮，打开新建string资源向导，填写**Name** （资源名称）和**Value** （资源值），选择**Resource folder** （资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/UzjJ2IA5Tx2-ymPniuq_7g/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=90F53BB7F8357020E43B44657879830A8277F0C7BFBFBE9B74F00A66BAB8F4DE)
   * **新建** **限定词目录** **资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/DUxj1eV4T9WX1D6_RA6FPw/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=335AF78D58FA5815121B7839537259E4DAC52665C2EDF49BBFBD73F112BBE27A)按钮，打开新建Qualifier向导，选择**Source set** （资源目录路径），在**Available qualifiers** 下选择[限定词](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/resource-categories-and-access#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/I12FwY77SNGvd-0SxFUH7Q/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F7A723FB59AC1AE2D60D045DC58BA3FB41F9D7CF3EBE25B9D095C6584ED3C9C)
   * **筛选限定词资源** **目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/vqMpUP9aS-apXu1yaYEBsw/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=595FFEE2B3EE06C82EDAB9A9FE8792374500724F169001BB8A54B24C89718C88)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/_O5gW3J0RQG7ppZt-DWw5A/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=848A6F5AEE28AAFDFC12B245BD30230D916AF6FD91EC527F271781B42608D861)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。
     * Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     * Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     * 单击：取消多行选择，切换为单选单元格模式。 说明
       >
       > 点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/YJjUgHinTTG_eLTxVXIfOQ/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=006E8205F9677B1E324000D8AFA21B9F874A67AC0E60AF3FB824D1F48C90AA68)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/cr65jFPlSHe177Cps0ToSg/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AD9EF0EFFF4351D4982656A9F8E8CAB2C6DD6F1671A003457BEEAFE4546602F)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/UGiD9X5eRC6KrXCHsujEVA/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=50668883FD16D02C7DABCE846115B41DAED4AB1B785D8C03E09CD89B5EA2C376)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/cDwB-Ez4StqkNZST281D2A/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5D1FC49C17958215ABC0AC18E926FC44E988F281E07827CBCCAAE6C8C66D8E9)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：
     * Cancel：取消粘贴。
     * Ignore：只创建无冲突项，跳过同名资源。
     * Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/C3-UigA1SDC_pMa0nvNaeg/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F88281B5B37339AB68E2E6F24E209FA5D6AC33BABBFF4B2F18D7B5818A692880)
   * **跳转至** **string.json源文件** **和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/5wyMJP0gSsCC3MiLxpaYFw/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECE7C104DC5248FA118DA9C739387B5F90E4C7A9BD8897FB6E887BB00390F5CD)
   * **删除** **资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/TcTKpgSST26YsnsdxwWYFA/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A8B87BE1E3F789890E103E07022C02818F024500E38D54CE4CFA72336C75645)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/RbYN-iPOQuWR250s1rlgXQ/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E494C06820B1D95CC4BCC235FE46B4F8229C1F7FB95939BBCF84131B6BA0E7EA)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key** ，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/a9AjxlUBQVO0aDbgnNWcIw/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DEA823E87B9039E4D2C93311F20933D7F84303D2E5DA2D550DDF0DFE6BB2783)

