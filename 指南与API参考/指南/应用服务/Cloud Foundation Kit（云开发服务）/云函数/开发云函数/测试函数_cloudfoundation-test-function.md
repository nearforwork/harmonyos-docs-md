# 测试函数

> 说明
>
> 下文以函数latest版本为例介绍测试方法。如果需要测试函数的已发布版本，可在已发布版本详情页面选择"函数代码"页签，参考方式二进行测试。

函数创建后可以在HarmonyOS 开发者中心测试函数的代码运行是否正常。进入测试界面有两种方式：

* 方式一：函数列表中点击函数名称右侧"操作"列的"测试"，在右侧弹出的"测试函数"界面进行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/9XfyUCOLS-etrYVIQd4_Uw/zh-cn_image_0000002840745819.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDC94FA44656A846BB2BC42A042C2518A86E6E7962A3F685A0601CED0B404CC8)
* 方式二：

  1. 在函数列表中点击已创建的函数名称，进入函数详情页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/F7jYp_EXSDGSQavczFohtg/zh-cn_image_0000002840625829.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BB570A624A8E476A77285E055246F7C1BBA1C1E0B858576D8C08F36C87AC71A)
  2. 选择"函数代码"页签，点击"测试函数"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/83OrqiJPTSqX6EwPq2lC9A/zh-cn_image_0000002812585974.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=0961F8277B0BB48002ED97BE946BF444BBB27158DCF02B2B7F49B9963B2411C5)
  3. 在右侧弹出的"测试函数"界面，使用默认测试事件、创建新测试事件或者使用已保存测试事件进行测试。

     * 使用默认测试事件：直接点击"测试"对函数进行测试。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/Qil12Q-NTIy3q9s-2Xy4aA/zh-cn_image_0000002812745978.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D493DDA39C8095B92DE92CC93808DB5CE5DED231B8BC44952985A60902F614)
     * 创建新测试事件：如果需要设置调用函数的请求消息体，可按照如下步骤配置测试参数，并可保存为测试事件方便后续继续使用。

       1. 在"事件"文本框中输入JSON格式的事件参数，点击"保存"。然后在"提示"弹出框中输入事件名称，配置完成后点击弹出框右下角的"确认"。

          > 说明
          >
          > "事件"文本框内输入的JSON对象，对应的是触发器的event事件格式，会透传给函数。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/2aNagHhkRYGkuRClKVUr2w/zh-cn_image_0000002840745821.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF3D478D9094457A18E33E605E128EB517C7DB4CF30AE2D92B499C8B405B40A9)
       2. 点击"测试"，函数处理事件并返回测试结果。

     * 使用已保存测试事件

       1. 在"测试函数"界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/LWgyMFrsTH-wpxHDXUlCFQ/zh-cn_image_0000002840625831.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=333CF7AE4EB564CD8873DCFFA5B444F4474EF1994AB24302AA55FD7278C79E67)展开已保存的测试事件列表，选择已配置的事件名称右侧的"加载"，然后点击"测试"，函数处理事件并返回测试结果。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Gv0E9e1fR5OJ4d00UdLXPw/zh-cn_image_0000002812585976.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3B776ABC9FFCB7FC5AE622201CDF6700858272CDE470ACFFA7DA2EFE13875BE)
       2. （可选）如果需要删除已添加的测试事件，可在测试事件列表中点击事件名称右侧的"删除"即可删除测试事件。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/xZQREhrkREqXDrPid5gu6Q/zh-cn_image_0000002812745980.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=9592640E78B5827CB94402B553EDDC0642DA36B2EDB9EC4ED4C33F6671DB8762)
  4. 查看测试结果。

     * 执行结果：展示测试后获得的响应结果。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/5WSF1f5STEu-I7eRhjtbww/zh-cn_image_0000002840745823.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DE9923947693BE6F9D436FA7C83C737E9B21650AE03A4204176F8DCD99FBE95)
     * 运行日志：展示函数运行过程中，通过logger API打印的日志，支持输出debug级别及以上日志（以下仅为日志输出示例）。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/zFDEz5srR0m86vW5FQ6obg/zh-cn_image_0000002840625833.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5F3A8728D564A17FD00A8B1A1260210C7739F63544AFFC4A4E1731B4AD1515D)
     * 执行摘要：展示该次测试请求相关信息。

       * 请求ID：该条测试请求的RequestID，在后台日志中体现为X-Trace-ID。
       * 持续时间：函数执行的端到端时间。
       * 执行版本：该次调用测试的具体函数版本。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/8rrUPQwRSSS81AcsRlM-nA/zh-cn_image_0000002812585978.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE9B694A2ED6793D099298E69D755C4B1B9B816797E612ECE4583765EA555795)
  5. "代码输入类型"为"在线编辑"的函数，测试过程中，如果需要修改函数入口文件代码，可直接在"函数代码"页签的代码编辑器中修改，然后点击页面底部的"提交"。当界面提示更新函数成功时，则可以点击"测试函数"对更改后的代码进行测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/HxwB1XmIRqSvf4F1d5AH6A/zh-cn_image_0000002812745982.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=B439EC592E6CAEF0BC2B7AD8548A8077DA373C9F394B290E26686400B8CAA0D7)

     "代码输入类型"为".zip文件"的函数，测试过程中，如果需要修改函数代码文件，可在本地修改且打包完成后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/V47rCRLKQ024H8E-aCZe2w/zh-cn_image_0000002840745825.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=92511EF88CED673105C7182384FC86B09081D6D5E6D671407FF9107FB77F5032)重新上传函数部署包，然后点击页面底部的"提交"。当界面提示更新函数成功时，则可以点击"测试函数"对更改后的代码进行测试。
     > 说明
     >
     > 如果代码更新量比较大，需要调整函数内存配置，可点击"内存配置"下拉框进行调整，然后再上传函数部署包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/yG401tUNRk-4mKG0sfxMtA/zh-cn_image_0000002840625835.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ED3B3E030C5F72145F219A21B0A0AFA4354D700DF997E029B99428326AD7A99)
  6. 函数测试无误后，可在"函数代码"页签点击"导出函数"导出函数部署包。导出包以"函数名称+函数版本.zip"格式命名，可查看函数结构和文件内容。

