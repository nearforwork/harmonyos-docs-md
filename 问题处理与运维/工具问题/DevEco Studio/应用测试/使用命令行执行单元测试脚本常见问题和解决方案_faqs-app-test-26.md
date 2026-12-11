# 使用命令行执行单元测试脚本常见问题和解决方案

## 问题现象

* **问题一：**

  使用cmd方式首次执行单元测试：hdc shell aa test -b com.example.myapplication -m entry_test -s unittest OpenHarmonyTestRunner -s class ActsAbilityTest -s timeout 15000执行失败，报错：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/h6DKgZy7QlOnGfuqLHHXmw/zh-cn_image_0000002628409558.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=930DB1BEF92684D6D18B123F6BB5D6A544675476197C30D293C8893B3E89C9AA "点击放大")
* **问题二：**

  使用命令行执行Local Test的时候，使用shell脚本或者在Python脚本的os.system()执行hvigorw test命令，单元测试用例不会执行；直接在Terminal下执行命令hvigorw test命令则可以正常执行。

## 解决方案

* **问题一解决方案：**

  **报错原因**：直接在cmd窗口执行脚本时需连接硬件设备，并将应用包entry-default-signed.hap和测试文件包entry-ohosTest-signed.hap安装到测试设备上，然后在cmd窗口中输入命令执行。在连接设备后，如果直接输入aa命令，由于设备上没有安装应用包和对应的测试文件包则会报错。

  **解决方案**：对于上述报错，可以通过以下两种方法解决：
  1. 先通过[DevEco Studio执行测试脚本](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/unittest-guidelines#deveco-studio执行测试脚本)，会自动把应用包和测试文件包安装在设备上并完成测试，然后在cmd中输入命令执行，即可执行成功。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/YEB_hay9SWySNE8OOAk0Jw/zh-cn_image_0000002628569456.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D1B63592119573139735683AE2C1DAA904CFD27EA8E3DF88861B946B825D529 "点击放大")
  2. 手动把包安装到设备上，在菜单栏的右上角点击run按钮完成包的编译。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/4TxYSFd7RBCxJk9IGl-97A/zh-cn_image_0000002658928775.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=539B140B29C803DC2AD6AF59246FFCE0BFC80EFA0AA1DA8994146F142F7C1B37)

     然后执行下面的命令手动把包安装在测试设备上，然后在cmd窗口输入命令即可执行成功，安装命令如下：

     hdc install工程存放的本地路径\工程名\entry\build\default\outputs\default\entry-default-signed.hap

     hdc install工程存放的本地路径\工程名\entry\build\default\outputs\ohosTest\entry-ohosTest-signed.hap

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/-4c5WT-_R56gZosDUXAR0g/zh-cn_image_0000002658808827.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=7598EA61F7F1CCCAB93B5B63DDA38930CD92FE4A14F1967600309CFC1DE65708 "点击放大")
* **问题二解决方案：**

  因为脚本执行环境缺少必要的环境变量，测试用例的路径解析依赖当前工作目录，脚本执行需切换到项目根目录。Terminal中执行hvigor、ohpm等命令时，默认使用内置的环境变量，无需额外配置。

