# 导入上架检测报告进行诊断

应用在AppGallery申请上架会对UX、稳定性、功耗、性能和兼容性等专项进行审核。从26.0.0版本开始，AppAnalyzer支持导入上架审核不通过的报告并进行诊断分析，帮助定位可能的故障原因并生成体检报告。

## 使用约束

* AppAnalyzer支持导入UX、功耗、性能专项报告进行诊断分析。
* AppAnalyzer仅支持对手机的报告进行诊断分析。

## 操作步骤

1. 点击菜单栏**Tools >** **AppAnalyzer** ，打开AppAnalyzer页面，点击底部**History** 打开历史报告页面，点击右上角的**Import** **> Release Check Report** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/SbQh9xXiSZCAoSn_atASVA/zh-cn_image_0000002793022900.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=721CC47567CDF9AAA6D2F2185728005D1883EC87F4E1AD9E71EBD3EE5A260740 "点击放大")
2. 确认需要导入的上架检测报告，点击**Import** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/K_pl54DiS5mX1uIysw09aQ/zh-cn_image_0000002821822839.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=D942216D1F031C036B4376EB4B93F8E158D29B18256248618F88F18856D56D8D)
3. 根据界面提示，确保即将导入的上架报告满足相关要求。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/oHo_T8-KTz2JDdtC_mPEfQ/zh-cn_image_0000002821822845.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=38949F0E671830BB16F71DD8165A11C0BC467CE485184ABA63999015FA9149A3)

   选择是否授权AppAnalyzer获取应用上架驳回问题关联的hiperf数据，用于诊断问题的可能故障原因。在**AppAnalyzer** 首页，点击底部**Settings** 也支持进行堆栈授权**。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/UajVHQkEQ_qyfbDAAubY5w/zh-cn_image_0000002821822849.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B89D558B556E5233B234CAD9201A6382320E74C53BAF6759B16F7B654D1458E)
4. 诊断完成后，会提示生成的体检报告的数量，请在当前的历史报告页面中查看对应的报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/_aA8rJC5SLyg3Aj4oKpr8Q/zh-cn_image_0000002792862932.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=1448ABAB3114F599C52FF7F76282065BDBAA62DBB01DC56E50CB37DDF96BAFA2)

5. 查看体检报告。
   * **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
   * **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
   * **优化建议**：针对可能的故障原因，给出对应的最佳实践，点击链接可跳转至官网文档。

   如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/mACCReZQRNuvEvaU01sjHQ/zh-cn_image_0000002821742837.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFD6B0739F93539171C0460BDB8FD9F92B2FAAC3C8D6DD4283792B7FAB9E1D97)

