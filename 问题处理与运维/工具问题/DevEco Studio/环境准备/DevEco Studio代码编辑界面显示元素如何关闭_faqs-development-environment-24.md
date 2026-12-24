# DevEco Studio代码编辑界面显示元素如何关闭

## 问题现象

场景一：DevEco Studio中，代码开发界面显示的白竖线如何取消？

在这个白竖线附近时，代码就会自动折行显示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/UZJtMgTWQCyC_-Ga4kJIHg/zh-cn_image_0000002710337997.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE9973E5069DAEBB2855AD3334A3B448345B8917A5ED630F9066DB33FECB2F79 "点击放大")

场景二：DevEco Studio中，代码编辑界面的灯泡图标如何关闭？

## 背景知识

代码开发界面的白竖线是一个视觉分割线，它允许用户设置一个特定的列数作为代码的宽度限制。当代码行超过这个限制时，编程工具会自动将代码换行到下一行，从而保持代码的整洁和可读性。

## 解决方案

场景一：

可以使用如下两种解决方案：

* 完全取消分割线： 在开发工具File->Settings->Editor->General->Appearance取消勾选show hard wrap and visual guides。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/fv9oPp1gT2GTP4UArkqOgg/zh-cn_image_0000002710178153.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=A870B5D5C2B4B247E306BCF41A7E4B61133E68236892ECA6E7D7C655748DE03D "点击放大")
* 增大代码的宽度限制： 在开发工具File->Settings->Editor->Code Style中增大Hard wrap值，如将其值改为1000。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/zKsFhjq4TnqStYzET8MfeA/zh-cn_image_0000002680498362.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7C06D6C0027285158573FBC589EBC7A1F2E9A7F5D0DD46BF7ED6136C45A19F9 "点击放大")

场景二：

在DevEco Studio中，选择File->Settings->Editor->General->Appearance，取消勾选Show intention bulb即可关闭灯泡图标。

## 常见FAQ

Q：过长的三元表达式会直接换行但不带缩进，是否有办法可以调节？

A：在IDE的setting中，Editor-Code Style-ArkTS下，找到Ternary operation，勾选下面的两个选项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/s-gb5e-IT1qld2eySAtvnw/zh-cn_image_0000002680658264.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8192EF3F66FCE87DEDD7D0EBD8AFA12391BB98CF6F81FCDE5922B38395F5ADB "点击放大")

Q：粘贴代码时，如何关闭编辑器自动格式化？

A：在IDE的setting中，Editor-General-Smart Keys下，找到Reformat on paste选项，下拉选择None。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/mte7rR5cRpaiTvrqm1fNMA/zh-cn_image_0000002710178187.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A72A47FBFDAD41B86C6AF1543F8419B5BA3328254A05EF9D3281AF4275E4098 "点击放大")

Q：在File -> Settings -> Appearance -> Editor -> Font设置字体大小大于14（比如设置为16），在File -> Settings -> Editor -> Color Scheme修改任意类型代码颜色，预览器颜色错乱。

A：设置代码颜色后需要按回车确认。

Q：如何使用快捷键批量注释代码？

A：选中需要注释的代码，按住ctrl + /键方可批量注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/mskleZwkQ52exQxCOG-ROA/zh-cn_image_0000002680498394.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4480B3B4B4243081AD839482A162EFCF43E4D079C696C92771E2FB53EF2BEE2 "点击放大")

