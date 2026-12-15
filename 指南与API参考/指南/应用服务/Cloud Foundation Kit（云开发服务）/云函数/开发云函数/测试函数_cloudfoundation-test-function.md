# 测试函数

> 说明
>
> 下文以函数latest版本为例介绍测试方法。如果需要测试函数的已发布版本，可在已发布版本详情页面选择"函数代码"页签，参考方式二进行测试。

函数创建后可以在HarmonyOS 开发者中心测试函数的代码运行是否正常。进入测试界面有两种方式：

* 方式一：函数列表中点击函数名称右侧"操作"列的"测试"，在右侧弹出的"测试函数"界面进行测试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/uKh90YpASO2412KGOOaXtg/zh-cn_image_0000002806146288.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE71665E0BEFFB4403C24C6135A1BCA7934DBFC42812D34E04BDBB04B68DBC92)
* 方式二：

  1. 在函数列表中点击已创建的函数名称，进入函数详情页面。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/5uAjWFrcRz2o-xFqYLUqDA/zh-cn_image_0000002834386047.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=F18EA426C00280D1769B4E99AEE68F5BB66287E49C899D424AAC8DD1126E1A0D)
  2. 选择"函数代码"页签，点击"测试函数"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/zLxNt5NbRLWUD1QMoqEyEA/zh-cn_image_0000002805986360.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=5377D8D49EA0C142C69BAC91457CF7C7484B6F932187C7F59E506D3FFB3167BE)
  3. 在右侧弹出的"测试函数"界面，使用默认测试事件、创建新测试事件或者使用已保存测试事件进行测试。

     * 使用默认测试事件：直接点击"测试"对函数进行测试。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/fAH3sutdQbuYfOHZf5yNgQ/zh-cn_image_0000002834466041.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCE20E16E4B9F58004E5E37BC86466EEA03A9C8054E8F57BBAF04D52BF237C12)
     * 创建新测试事件：如果需要设置调用函数的请求消息体，可按照如下步骤配置测试参数，并可保存为测试事件方便后续继续使用。

       1. 在"事件"文本框中输入JSON格式的事件参数，点击"保存"。然后在"提示"弹出框中输入事件名称，配置完成后点击弹出框右下角的"确认"。

          > 说明
          >
          > "事件"文本框内输入的JSON对象，对应的是触发器的event事件格式，会透传给函数。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/RPFdZKuORZWZCI4q4RYOnQ/zh-cn_image_0000002806146290.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=4604CD3C2C3CE59EE2940EAC2F5CB9BCB04CF514BB3A8FDA11A9145208507966)
       2. 点击"测试"，函数处理事件并返回测试结果。

     * 使用已保存测试事件

       1. 在"测试函数"界面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/sCRoKwsrS5-ImAj182TdSg/zh-cn_image_0000002834386049.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=853E7EFB983C4BA305B8A37ABBF15295B5A4BD70A465FFC540EE5F70374700A5)展开已保存的测试事件列表，选择已配置的事件名称右侧的"加载"，然后点击"测试"，函数处理事件并返回测试结果。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/0cHJ67k8Sk2YJxt3JASNjA/zh-cn_image_0000002805986362.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFF9482D1C24276949D807852A913D8E0339800CA4FB94DB7B2C1E90FEC52CE7)
       2. （可选）如果需要删除已添加的测试事件，可在测试事件列表中点击事件名称右侧的"删除"即可删除测试事件。

          ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/iYlKC8w8QY2RLNfQ4XHFSg/zh-cn_image_0000002834466043.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ACBE6C664A831C9F4FD42E7F3B23DF88FC090700692B758207F8EB09EBC4125)
  4. 查看测试结果。

     * 执行结果：展示测试后获得的响应结果。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/T_WaUcmmSRiItdE7Py5Fgg/zh-cn_image_0000002806146292.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=E84428F0759C1F1091FD3F8F7BC3B8F560392B7FF03018CFCD82ACB1F5051D2C)
     * 运行日志：展示函数运行过程中，通过logger API打印的日志，支持输出debug级别及以上日志（以下仅为日志输出示例）。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/xOiYWe3xRuGxJSogB_kZqQ/zh-cn_image_0000002834386051.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=397EB0CD171B001A5BE730E401DFF5D7B150115AEBEF6012C5281347D5917C33)
     * 执行摘要：展示该次测试请求相关信息。

       * 请求ID：该条测试请求的RequestID，在后台日志中体现为X-Trace-ID。
       * 持续时间：函数执行的端到端时间。
       * 执行版本：该次调用测试的具体函数版本。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/DSw5uYujShiYIca7TwI8rw/zh-cn_image_0000002805986364.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=19B81953E3CF23573FFD9E26A3D736CF9CC9735FE76FB1AC5EA443CBFA0570CB)
  5. "代码输入类型"为"在线编辑"的函数，测试过程中，如果需要修改函数入口文件代码，可直接在"函数代码"页签的代码编辑器中修改，然后点击页面底部的"提交"。当界面提示更新函数成功时，则可以点击"测试函数"对更改后的代码进行测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/-Bs-KWjkQ0CWTHPkduKFRQ/zh-cn_image_0000002834466045.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2903B5C2FE14B7B81472B5F7ACD28830AEFEBC097A29FB4ACBF7B2B09EA52FB)

     "代码输入类型"为".zip文件"的函数，测试过程中，如果需要修改函数代码文件，可在本地修改且打包完成后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/kr0QfXAgRRmIlPZcp1EDPA/zh-cn_image_0000002806146294.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EFDADF07092AEE99A845E486CDB41F4F79E6F28AB91725C80B9C3606CC33E9C)重新上传函数部署包，然后点击页面底部的"提交"。当界面提示更新函数成功时，则可以点击"测试函数"对更改后的代码进行测试。
     > 说明
     >
     > 如果代码更新量比较大，需要调整函数内存配置，可点击"内存配置"下拉框进行调整，然后再上传函数部署包。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/au5phWGkTwi-FAdemY-ZkA/zh-cn_image_0000002834386053.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=297BD7ACAB47C2CEE1B0D2474E1AE0A88A4415810FB798D5C34E2AC2B2E20587)
  6. 函数测试无误后，可在"函数代码"页签点击"导出函数"导出函数部署包。导出包以"函数名称+函数版本.zip"格式命名，可查看函数结构和文件内容。

