# 创建新工程Create Project为空白如何解决

## 问题现象

1. 创建新工程时，Create Project为空白。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/PPRJ7XJySHySKfLJDV8FdQ/zh-cn_image_0000002628405062.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B42B6A480BE3D9614292B9A3649AE120EBBDA70F2DD4377E1ECBE906A01E055 "点击放大")

2. 环境变量JAVA_HOME没有指向有效的jvm。

   ```shell
   The environment variable JAVA_HOME with the value of does not point to a valid JVM installation。
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/Mk6EaMRgSvGoQMupPDfQpQ/zh-cn_image_0000002658924283.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=84F6C19D5FFB092030C3CADF1BC6D8DC78D4EF877D832CB1014E1446CB947879 "点击放大")

## 背景知识

[DevEco Studio](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-tools-overview?ha_source=sousuo&ha_sourceId=89000251)是基于IntelliJ IDEA Community开源版本打造，面向HarmonyOS应用/元服务开发场景的一站式集成开发环境。提供AI辅助编程、编译构建、UI实时预览、代码调试、性能调优、模拟器等功能，帮助高效开发HarmonyOS应用及元服务。

## 问题定位

解决问题的核心思路就是jcef有没有打开，按照如下步骤进行排查：

1. 检查DevEco Studio是否存在报错：Too many restarts of GPU-process (jcef)。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/_G5EQmxCTuSVhdKYRcAA4Q/zh-cn_image_0000002658804333.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAC27B203FA34C7B299074E0691B85FCFC44CC229A677D6636E85B61852509BB "点击放大")

2. 查看DevEco Studio依赖的jbr路径下，jvm.dll与chrome_elf.dll是否存在，如果不存在很可能是被杀毒软件误删除了。 jvm.dll路径：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/aFwbXIhYRDOO_Ay4_0UchA/zh-cn_image_0000002628564972.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=18F0DA56255C5DBFD3173D17E581A72F5EC2BB089211574613A442FA054C68B8)

   chrome_elf.dll路径：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/4IH5h1XJS0qMahlU0njtEA/zh-cn_image_0000002628405072.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=077E70995BE99996B9D11FC99C48F8F49DA7E31D8F370BFD01F0B9BC0626B056)
3. 开发者的环境可能和沙箱环境是否冲突，检查ide.browser.jcef.sandbox.enable=false是否勾选。

## 分析结论

* IntelliJ IDEA底层架构的jcef窗口组件的GPU兼容性问题。需要勾选jcef.gpu.disable选项。
* DevEco Studio依赖的jbr路径下没有jvm.dll与chrome_elf.dll文件。DevEco Studio的界面主要是两种swing和jcef，jcef就相当于在开发浏览器的预览，浏览器的预览功能需要依赖chrome的动态链接库，没有这个文件，所有的jcef都起不了。
* 开发者的环境可能和沙箱环境冲突。需要把沙箱屏蔽关掉，就可以正常的打开jcef：ide.browser.jcef.sandbox.enable=false。

## 修改建议

根据如下建议修改，查看是否能解决问题（不是所有选项都要改掉）：

* 按照图示开启jcef.gpu.disable：help->find action，输入registry，点击生成registry界面；registry界面中勾选jcef.gpu.disable选项。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/H6nUji8PROCJEOIzCsI57w/zh-cn_image_0000002658924287.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E949D719667AFB36D26A47D3A7B20F9C9077BEABE394490238B924F9CC441D7 "点击放大")

* 找杀毒软件，将文件添加到白名单并恢复文件。或者重新安装应用，在杀毒软件提示拦截的时候放行。
* 直接添加ide.browser.jcef.sandbox.enable=false，通过Help -> Edit Custom Properties...打开对应的配置页面，在后面添加ide.browser.jcef.sandbox.enable=false即可。

## 总结

DevEco Studio在运行过程中会遇到页面打开空白的情况，这个问题与GPU兼容性有关，特别是在使用Native调试堆栈可视化功能时，通常发生在电脑GPU不兼容或在云桌面环境下使用DevEco Studio的情况下。如果发现多数页面都空白，例如Create Project、Project Structure等页面，大概率是IDE的jcef配置有问题，着重从这方面开始排查问题即可。

