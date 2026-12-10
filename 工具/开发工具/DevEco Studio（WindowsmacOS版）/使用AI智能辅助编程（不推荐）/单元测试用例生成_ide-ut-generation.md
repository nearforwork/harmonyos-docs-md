# 单元测试用例生成

根据选中的ArkTS方法名称，CodeGenie支持自动生成对应单元测试用例，提升测试覆盖率。

## 使用约束

* 该功能最多支持解读30000字符以内的代码片段。
* ArkUI代码、生命周期函数、@Extend/@Styles/@Builder修饰的函数、private修饰的私有函数不支持生成单元测试用例。
* 单元测试用例生成时使用HarmonyOS Ask智能体。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标，完成登录后，在ArkTS文档中，光标放置于方法名称上或框选完整的待测试方法代码块，右键选择**CodeGenie > Generate UT**，开始生成单元测试用例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/WlkZ0BubQ5aTcfm4MJq6gg/zh-cn_image_0000002821822553.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AD8C07A441D81719581A119F73520C5B449499E9A678CD2A9EC801BEE148163)

2. 在问答对话区生成单元测试用例后，点击Code Genie问答区中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/65FZ4H9GS7CbG0717H7GQw/zh-cn_image_0000002793022622.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2CA13DD8717FA7A5A0F8649FE23E60A889A47D54BDB41C9C4387263C43D339D)可复制生成的代码，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/5dg3lyM0Q2CjHbR7mNJrwQ/zh-cn_image_0000002792862650.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=696C0F122A0DD65C3785EB4F85B2BA43CFDF0906E12EB3127D1A2DB6857C8B43)将生成的代码插入到代码文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/DN3UdsmwQ9e3tZzMkGpVbg/zh-cn_image_0000002792862654.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=5842E253D491E94C383E2A777706A470FECB163465510EE1EC8C9E396943F349)弹出文件另存为框，填写文件名称后点击**OK**按钮保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/O_JzfhqmTHib0uCfySutGA/zh-cn_image_0000002792862646.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAB7BBF6830CBF795A1AABB61267287AF81F477D76FE607EBF9DDAB528567CA2 "单击放大")

3. 生成的单元测试用例文件被保存在待测函数所在模块下的**ohosTest/ets/test**目录，目录结构和待测函数保持一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/AaZMOf97RGG5JpMQRF5IRw/zh-cn_image_0000002821742561.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6F12BE579BB904519F14DCADDA8E076F7860E7BF4B518FD280CDA68409B8F1E)

4. 运行单元测试用例，具体请参考[运行测试用例](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-instrument-test#section14415226122419)。

