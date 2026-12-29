# 导入上架检测报告进行诊断

应用在AppGallery申请上架会对UX、稳定性、功耗、性能和兼容性等专项进行审核。从26.0.0版本开始，AppAnalyzer支持导入上架审核不通过的报告并进行诊断分析，帮助定位可能的故障原因并生成体检报告。

## 使用约束

* AppAnalyzer支持导入UX、功耗、性能专项报告进行诊断分析。
* AppAnalyzer仅支持对手机的报告进行诊断分析。

## 操作步骤

1. 有两种方式导入报告：
   * 方式一：从26.0.1版本开始，点击菜单栏**Tools >** **AppAnalyzer** ，打开AppAnalyzer页面，点击**Import Report** ，选择**Release Check Report** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/xBjNMD0cQnSztO2JXECTfA/zh-cn_image_0000002818957384.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC3B9C7B759C9F4213494A0CD04D28C3F4310A8818EC29D8338CBF354EA50EA7)
   * 方式二：点击菜单栏**Tools >** **AppAnalyzer** ，打开AppAnalyzer页面，点击底部**History** 打开历史报告页面，点击右上角的**Import** **> Release Check Report** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/9KaJpH7JR9CC8hF5cE8j1A/zh-cn_image_0000002847077065.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEAE27777D326013DD2D2635F01D7EBC5E1B86B8D454E06648DF33B31B9059FE "单击放大")
2. 确认需要导入的上架检测报告，点击**Import** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/araaf7u3TMKKTH__VZjarg/zh-cn_image_0000002821822839.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0062C2E1D633CC58FD6C9B004333D757A8F1EF76AAEB3C9AE434C01A9AC75177)
3. 根据界面提示，确保即将导入的上架报告满足相关要求。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/uBm-mafZQlCZxXWJPXEQCQ/zh-cn_image_0000002821822845.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD559CDA8FF37F7462BC321ADAA0F6513FC1EE5FBC7C21E8B1848E64F78C2149)

   选择是否授权AppAnalyzer获取应用上架驳回问题关联的hiperf数据，用于诊断问题的可能故障原因。在**AppAnalyzer** 首页，点击底部**Settings** 也支持进行堆栈授权**。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/EwKTg5ghQeuoOUG599EScw/zh-cn_image_0000002821822849.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C3012EE616897BB665F4319635C8DBCD883688A18BD323DC1883295B7C2E109)
4. 诊断完成后，会提示生成的体检报告的数量，请在当前的历史报告页面中查看对应的报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/BqmxQmVFQlKWL3NzH65qrQ/zh-cn_image_0000002792862932.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=27AD5E33A530822D635F33BED8F93AC17CF7FA9AE14DF71291A814057C3FCA44)

5. 查看体检报告。
   * **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
   * **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
   * **优化建议**：针对可能的故障原因，给出对应的最佳实践，点击链接可跳转至官网文档。

   如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/qgw3vRS-TDGELORQv7hILA/zh-cn_image_0000002821742837.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1119AAE10F7CC36DB0F99923084B12EF114318D9CA9A0EFD249E6F47147AAC40)

