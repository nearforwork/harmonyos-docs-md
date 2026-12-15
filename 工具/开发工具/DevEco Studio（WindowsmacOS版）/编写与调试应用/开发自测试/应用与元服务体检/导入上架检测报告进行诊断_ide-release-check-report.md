# 导入上架检测报告进行诊断

应用在AppGallery申请上架会对UX、稳定性、功耗、性能和兼容性等专项进行审核。从26.0.0版本开始，AppAnalyzer支持导入上架审核不通过的报告并进行诊断分析，帮助定位可能的故障原因并生成体检报告。

## 使用约束

* AppAnalyzer支持导入UX、功耗、性能专项报告进行诊断分析。
* AppAnalyzer仅支持对手机的报告进行诊断分析。

## 操作步骤

1. 点击菜单栏**Tools >** **AppAnalyzer** ，打开AppAnalyzer页面，点击底部**History** 打开历史报告页面，点击右上角的**Import** **> Release Check Report** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/SmxICmYBToadNrJZaEpwmw/zh-cn_image_0000002793022900.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=189315EBE981AE6B80A73A96518301B726C3D550A5BA5790CD273CF5AF70AFA7 "单击放大")
2. 确认需要导入的上架检测报告，点击**Import** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Zv-CEw8tR3ij0NsBzRufhA/zh-cn_image_0000002821822839.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DC2DF4D245902990D5D0BD82D3C6718716894F9E828770874DA5AE1934B77E8)
3. 根据界面提示，确保即将导入的上架报告满足相关要求。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/6t3-OCU4TpKi1MRpEgCbeA/zh-cn_image_0000002821822845.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C93E75CE7B3169CE58F5C7D756177322594E87CDF0306E504C21DBF9296D83E)

   选择是否授权AppAnalyzer获取应用上架驳回问题关联的hiperf数据，用于诊断问题的可能故障原因。在**AppAnalyzer** 首页，点击底部**Settings** 也支持进行堆栈授权**。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/-l8Fc1xIRlqW3hI54MlmyA/zh-cn_image_0000002821822849.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E2A3971BCCFE1C99123A49F6DF2CAC716CDA0128BF41CD7BB4143975476F811)
4. 诊断完成后，会提示生成的体检报告的数量，请在当前的历史报告页面中查看对应的报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/uX8heT3mToSZVwMR0GC8fg/zh-cn_image_0000002792862932.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=74E5B7F2FA47DB3B6FC90DA3692AA4A09EB255551A9B3E4E70A28C49FE5909A4)

5. 查看体检报告。
   * **源文件、调优文件（包含trace文件和调用栈文件）或snapshot文件、时间戳等**：点击源文件可跳转到问题源码，点击调优文件或snapshot文件支持直接拉起性能分析工具Profiler并导入性能检测的问题数据进行调优分析，点击时间戳可以打开Profiler并定位到问题发生的时间范围。
   * **分析文档**：点击链接可跳转至官网文档，参考文档对检测出来的问题进行分析。
   * **优化建议**：针对可能的故障原因，给出对应的最佳实践，点击链接可跳转至官网文档。

   如果在体检中遇到问题，可点击报告右上角的**User Feedback**向我们反馈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/OQ1fi_qdRz2T7V_hlHAlfQ/zh-cn_image_0000002821742837.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=68B7BB3D56B0D667915B011A7989D0346851A0F2831B3108F6347C64A7409961)

