# A2A输出配置

"A2A输出配置"可为Agent的输出增加"卡片"展示。卡片展示效果如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/pI2MuyttTeCRAbm202fzAA/zh-cn_image_0000002778685027.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=004049884C45332CDBD809AEB1C2BF0ECFDEDF32578F5A47DADF1F22B6588FF4 "点击放大")

**输出配置名称** ：此处填写的名称必须与云侧Agent返回的绑卡数据中的cardName保持一致。云侧绑卡数据结构参考[卡片数据定义](https://developer.huawei.com/consumer/cn/doc/service/response-data-0000002505931382#section1776154905619)。

**输出配置描述**：描述卡片内容即可。

**输出参数**：根据云侧Agent返回的卡片数据信息进行配置，可在默认的cardData下面添加参数。

参数名称：云侧Agent返回参数的名称。

参数描述：描述该参数的含义。

参数类型：云侧Agent返回参数的类型，数据类型包含String、Integer、Boolean、Double、Object、Array和Float。

输出配置示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/A8tz9gHvSRel6Q3zQMwrsA/zh-cn_image_0000002751190926.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D68E8C15E73FFA6CE7F29343A88E8D25373D027DD25707FEB87FFD1AD9C3711 "点击放大")

Agent Server向Agent Client基于SSE协议推送结果示意：

```screen
{
  "jsonrpc": "2.0",
  "id": "learn-rpc-location-20260923-140551",
  "result": {
    "taskId": "learn-location-20260923-140551",
    "kind": "artifact-update",
    "append": false,
    "lastChunk": true,
    "final": true,
    "artifact": {
      "artifactId": "******",
      "parts": [
        {
          "kind": "text",
          "text": "当前位置为南京市，2026-09-24：白天小雨、夜间阴，气温 22～27°C，降水概率 50%，东风3级。"
        },
        {
          "kind": "data",
          "data": {
            "cardsInfo": [
              {
                "cardName": "weatherSummary",
                "cardData": {
                  "locationLabel": "南京市",
                  "dateLabel": "明天 · 09/24",
                  "temperature": "22～27°C",
                  "condition": "小雨",
                  "summary": "全天气温 · 最低～最高",
                  "detail": "降水概率 50% · 东风3级",
                  "weatherIcon": "{{icon的url地址}}"
                },
                "displayType": "EmbedMarkdown"
              }
            ]
          }
        }
      ]
    }
  }
}
```

**绑定卡片**：完成输出参数配置后，点击"编辑卡片"进入卡片选择页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/iYAFzk0QSLup87OQKN0HVA/zh-cn_image_0000002749205820.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=425BCBEEF1F25B81AA9ABF2D24D85BBFEE2A99731A3182FF375DA56718C21E7C "点击放大")

进入绑卡页面后点击"我的卡片"，点击"+新增"创建卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/sy0FaXlhSuGaG3Y1zWBCTQ/zh-cn_image_0000002749045938.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=82B364B23C54A1D5AE18570A457102F9F87F49601B05B6A7236B39140DF858C6 "点击放大")

**创建卡片** ：选择"标准创建"，输入卡片名称（自定义即可）和卡片描述后点击"新建"进入卡片编辑页面。卡片创建也可以采用AI生成的方式，具体参考[卡片](https://developer.huawei.com/consumer/cn/doc/service/development-card-0000002763006537)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/9A54h1EQSTScrWXIXh39Sw/zh-cn_image_0000002778685029.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB8942F5806CE1514A7616879195923E09A356EECFC012DA1F2BAAAAAC5DE6C6 "点击放大")

**编辑卡片**

**自定义变量**：进入卡片编辑页面后首先在变量页面进行添加变量，自定义变量名称，变量类型选择Object（必须与A2A输出配置保持一致），把卡片参数配置到默认值编辑框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/PoMOeDJRS0qaKsfJK1B5IA/zh-cn_image_0000002780912911.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5C4874615A9EAD2EDBC9D8149F511CE5903EE00D76DA92FCC8776B5769D8CF9 "点击放大")

**卡片设计**：绑定好变量后在组件页面进行卡片设计，可以添加布局组件和基础组件（也可以在模板页面选择合适模板直接使用或者改造使用），添加完组件后，点击内容区的（x）可以进行变量绑定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/HZJnFQh7Rzy7LZbDhe2s7Q/zh-cn_image_0000002749205822.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FB1FE6AB92929CF1E9529A51F33BE7C5D86DDE29D7EF824EC57D43BB1D0D373 "点击放大")

此时，返回卡片绑定页面后，可以在"我的卡片"中看到自己已经发布的卡片。点击"添加"按钮，表示使用这张卡片承载Agent的答复结果。此处绑定变量的映射关系，就是绑定Agent的输出中，各个字段分别映射到卡片的哪些输入变量中。完成此处绑定后，运行态的数据关系就确定了。Agent返回的各个字段，按这个界面的绑定关系给卡片的输入变量，而卡片的输入变量与卡片上各个组件的绑定关系，是上面创作卡片时你设置的(x)决定的。有了这两层绑定关系，就可以做到Agent的输出呈现在卡片中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/K1lKyJmaQtyKGzOrewbr6A/zh-cn_image_0000002749045940.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2D8C548BCAC7B119E27C3E52FBB002A801D4E8EBF27D9C8958121D64064971C "点击放大")

**提示：** 若修改卡片配置，需要在新版本卡片发布后，在绑卡页面点击"**立即升级** "后**保存**才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/Vbypno8ZR9yjzMV02YDhNg/zh-cn_image_0000002778685031.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=C18CB92E1AAD01CB5355F64F9C801D3FC958493085BF5F65047AC16C7FF5EAC2 "点击放大")

绑定卡片建议使用真机测试功能进行验证，以手机上的展示效果为准。

