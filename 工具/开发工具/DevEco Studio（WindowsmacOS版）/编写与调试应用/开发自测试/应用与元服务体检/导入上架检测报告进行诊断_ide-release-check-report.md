# 导入上架检测报告进行诊断

应用在AppGallery申请上架会对UX、稳定性、功耗、性能和兼容性等专项进行审核。从26.0.0版本开始，AppAnalyzer支持导入上架审核不通过的报告并进行诊断分析，帮助定位可能的故障原因并生成体检报告。

## 使用约束

* AppAnalyzer支持导入UX、功耗、性能专项报告进行诊断分析。
* AppAnalyzer仅支持对手机的报告进行诊断分析。

## 操作步骤

1. 点击菜单栏**Tools >** **AppAnalyzer** ，打开AppAnalyzer页面，点击底部**History** 打开历史报告页面，点击右上角的**Import** **> Release Check Report** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/Db6wcLbRSLqpgEh_2NPJbA/zh-cn_image_0000002793022900.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC5400FC28EE5F8082896C515E53BD577B68458098A2021D66572AA400AF4C2C "单击放大")
2. 确认需要导入的上架检测报告，点击**Import** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/FgRHtsyWRYGxX_G31EJd2w/zh-cn_image_0000002821822839.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCFBD64AE9574B7B6EE9951A24EB39BB6546A9DCCE15440FDF6B1EAD4F0E0269)
3. 根据界面提示，确保即将导入的上架报告满足相关要求。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/M_qLfONSSoqN8SBqt3Y1EA/zh-cn_image_0000002821822845.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=394AA8E434C480B9D8D5E7EA9E3F4CA7A6AD4768A793EE50B8B19E7AB54061C8)

   选择是否授权AppAnalyzer获取应用上架驳回问题关联的hiperf数据，用于诊断问题的可能故障原因。在**AppAnalyzer** 首页，点击底部**Settings** 也支持进行堆栈授权**。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/VO89w7gcSnqhC1UvGhCelQ/zh-cn_image_0000002821822849.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=744AB7EEFA86D1BC713E18CDB1BF39E6866E524E9EB3B77F15E049AF00343628)
4. 诊断完成后，会提示生成的体检报告的数量，请在当前的历史报告页面中查看对应的报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/eEPROuKlR86MSv20m9CsxQ/zh-cn_image_0000002792862932.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=1520FC4E61B7DFFF1155B428F053F06F727C766BBC5FD5E648CD98873AC1B39C)

5. 查看体检报告。
   * **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
   * **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
   * **优化建议**：针对可能的故障原因，给出对应的最佳实践，点击链接可跳转至官网文档。

   如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/XnPXIqP-QEWE9t_qNyeieA/zh-cn_image_0000002821742837.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=F47627159D02283475A37BE76E8935EC9751D79909B601A6C122E838853199C2)

