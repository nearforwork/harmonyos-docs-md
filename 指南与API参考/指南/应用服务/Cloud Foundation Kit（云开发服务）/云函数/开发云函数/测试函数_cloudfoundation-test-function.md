# 测试函数

> 说明
>
> 下文以函数latest版本为例介绍测试方法。如果需要测试函数的已发布版本，可在已发布版本详情页面选择"函数代码"页签，参考方式二进行测试。

函数创建后可以在HarmonyOS 开发者中心测试函数的代码运行是否正常。进入测试界面有两种方式：

* 方式一：函数列表中点击函数名称右侧"操作"列的"测试"，在右侧弹出的"测试函数"界面进行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/rQRmLHWqTgadKdxIon9FSg/zh-cn_image_0000002801148086.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=19847B827D1678284FF518E101D377864815E5AF628F0A0DDC31FAC87885E5C5)
* 方式二：

  1. 在函数列表中点击已创建的函数名称，进入函数详情页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/l8s8xxNWS6yGNyJGEvqqfw/zh-cn_image_0000002829707941.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B5FC0A350A2410C400B3E5641089D48A12DC6B712B4AEE0B60F3274499F24E5)
  2. 选择"函数代码"页签，点击"测试函数"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/i4ahr7UaQkmi6fYP5XYV6A/zh-cn_image_0000002829747883.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A625C778DF4A84770376F9E436BD151648B001835D1ACF465263B0D138BD04D)
  3. 在右侧弹出的"测试函数"界面，使用默认测试事件、创建新测试事件或者使用已保存测试事件进行测试。

     * 使用默认测试事件：直接点击"测试"对函数进行测试。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/nsPN5AORSVSPaExbjrlksg/zh-cn_image_0000002801308030.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F6EB67137FE1E3C6FF4562ACD272BDA2A8816002D5EAE11209633A883AD2A5)
     * 创建新测试事件：如果需要设置调用函数的请求消息体，可按照如下步骤配置测试参数，并可保存为测试事件方便后续继续使用。

       1. 在"事件"文本框中输入JSON格式的事件参数，点击"保存"。然后在"提示"弹出框中输入事件名称，配置完成后点击弹出框右下角的"确认"。

          > 说明
          >
          > "事件"文本框内输入的JSON对象，对应的是触发器的event事件格式，会透传给函数。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/9WFp2jMST-659zK1u0zB2g/zh-cn_image_0000002801148088.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5398D18884E6641B5046F5171D30519D41926B0F069670D7DD0EB6F75F07A03)
       2. 点击"测试"，函数处理事件并返回测试结果。

     * 使用已保存测试事件

       1. 在"测试函数"界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/3MgSfr8NQwGtFi8oU3U9Rw/zh-cn_image_0000002829707943.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9CADA8CE2ADEA82F61D0FB39D465FE542E3D48F66697252E2EC384DE6AD2CC9)展开已保存的测试事件列表，选择已配置的事件名称右侧的"加载"，然后点击"测试"，函数处理事件并返回测试结果。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/WTIswx5sSj6Gg7GEpuUm9A/zh-cn_image_0000002829747885.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBE4B7FFAB2A4ECA8BF672469343657FB99A325F2D8E6DD56CA7D83CC81DB7C7)
       2. （可选）如果需要删除已添加的测试事件，可在测试事件列表中点击事件名称右侧的"删除"即可删除测试事件。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/Gx9-f3mnQ6qBQuK0vpFbxg/zh-cn_image_0000002801308032.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C9CCB11C74FE70056C7F4295810D080B185965F68D6A2065876B978C63EEF50)
  4. 查看测试结果。

     * 执行结果：展示测试后获得的响应结果。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/h3IFwNutTXyyG_PIpc-Z5g/zh-cn_image_0000002801148090.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5991C9DF9B6A65FAEE431D60415435BC15B1E8B5A999D224E37DEFFBBFBCC71)
     * 运行日志：展示函数运行过程中，通过logger API打印的日志，支持输出debug级别及以上日志（以下仅为日志输出示例）。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/0cOvAHe6SIyEiqI2yUDvLA/zh-cn_image_0000002829707945.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DAADB48144E47CA34086EEFDF10238C6475DE987D2FD87E9F9CBC03A2039CA6)
     * 执行摘要：展示该次测试请求相关信息。

       * 请求ID：该条测试请求的RequestID，在后台日志中体现为X-Trace-ID。
       * 持续时间：函数执行的端到端时间。
       * 执行版本：该次调用测试的具体函数版本。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/n0IxgUg9QrmFHrsyydsPfw/zh-cn_image_0000002829747887.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=53749E8911D1447758DAFB79DABFEB86281A2763691D0EF04953774DF2923AC3)
  5. "代码输入类型"为"在线编辑"的函数，测试过程中，如果需要修改函数入口文件代码，可直接在"函数代码"页签的代码编辑器中修改，然后点击页面底部的"提交"。当界面提示更新函数成功时，则可以点击"测试函数"对更改后的代码进行测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/0IMTcS3iQo6Toy_SZn-yXQ/zh-cn_image_0000002801308034.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=048DA78E53814D9EE14A60EDBBB24606E8F5A825E8D9A8045CD965C4733A1149)

     "代码输入类型"为".zip文件"的函数，测试过程中，如果需要修改函数代码文件，可在本地修改且打包完成后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/1RiQ4rXqQx6VR0Aq2DwKxg/zh-cn_image_0000002801148092.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=B171CE97C4F77566D8CA6CF1F8CCD9F9460E0047233A63B0EEB4BD87E1897269)重新上传函数部署包，然后点击页面底部的"提交"。当界面提示更新函数成功时，则可以点击"测试函数"对更改后的代码进行测试。
     > 说明
     >
     > 如果代码更新量比较大，需要调整函数内存配置，可点击"内存配置"下拉框进行调整，然后再上传函数部署包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/GusyWNOZQimuR66kd7EdmA/zh-cn_image_0000002829707947.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0219458A7FCB15DCE95D77A235AD571D562BA05283F6444BD5530FEFF616477)
  6. 函数测试无误后，可在"函数代码"页签点击"导出函数"导出函数部署包。导出包以"函数名称+函数版本.zip"格式命名，可查看函数结构和文件内容。

