# A2A输出配置

"A2A输出配置"可为Agent的输出增加"卡片"展示。卡片展示效果如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/pI2MuyttTeCRAbm202fzAA/zh-cn_image_0000002778685027.jpg?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=6621A956DE67E82B32CF0C2CF918EB69FAEA1C24E464B5EE7ABD63B6901A2563 "点击放大")

**输出配置名称** ：此处填写的名称必须与云侧Agent返回的绑卡数据中的cardName保持一致。云侧绑卡数据结构参考[卡片数据定义](https://developer.huawei.com/consumer/cn/doc/service/response-data-0000002505931382#section1776154905619)。

**输出配置描述**：描述卡片内容即可。

**输出参数**：根据云侧Agent返回的卡片数据信息进行配置，可在默认的cardData下面添加参数。

参数名称：云侧Agent返回参数的名称。

参数描述：描述该参数的含义。

参数类型：云侧Agent返回参数的类型，数据类型包含String、Integer、Boolean、Double、Object、Array和Float。

输出配置示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/A8tz9gHvSRel6Q3zQMwrsA/zh-cn_image_0000002751190926.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AA160510FD5E3B4D47E4951F004990F5E25010B2C5D807240E3E23D416C5B41 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/iYAFzk0QSLup87OQKN0HVA/zh-cn_image_0000002749205820.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=772FA51C57F52C17E33AA6FB66AAAC0A9D5FE84F453B2F62E12FB739272404D1 "点击放大")

进入绑卡页面后点击"我的卡片"，点击"+新增"创建卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/sy0FaXlhSuGaG3Y1zWBCTQ/zh-cn_image_0000002749045938.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF6B7BB3934200FB233A3938E8FAF6ED3277F497C356E45D77741FD48F60FA1F "点击放大")

**创建卡片** ：选择"标准创建"，输入卡片名称（自定义即可）和卡片描述后点击"新建"进入卡片编辑页面。卡片创建也可以采用AI生成的方式，具体参考[卡片](https://developer.huawei.com/consumer/cn/doc/service/development-card-0000002763006537)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/9A54h1EQSTScrWXIXh39Sw/zh-cn_image_0000002778685029.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=28E7701917FB62F46B57BC92120C29C9ACBAC5DE87387999C290EDB204604ADC "点击放大")

**编辑卡片**

**自定义变量**：进入卡片编辑页面后首先在变量页面进行添加变量，自定义变量名称，变量类型选择Object（必须与A2A输出配置保持一致），把卡片参数配置到默认值编辑框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/PoMOeDJRS0qaKsfJK1B5IA/zh-cn_image_0000002780912911.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D86AF04DC11B2EF553B5082B98CF0ED5D1F1293BB1E94B0C9A301BAB7AFFEAC "点击放大")

**卡片设计**：绑定好变量后在组件页面进行卡片设计，可以添加布局组件和基础组件（也可以在模板页面选择合适模板直接使用或者改造使用），添加完组件后，点击内容区的（x）可以进行变量绑定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/HZJnFQh7Rzy7LZbDhe2s7Q/zh-cn_image_0000002749205822.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=32E19E2B8690763C3CA5A299FBD2D9613C7BFDEF2ECEFE7F16976B2F2219C435 "点击放大")

此时，返回卡片绑定页面后，可以在"我的卡片"中看到自己已经发布的卡片。点击"添加"按钮，表示使用这张卡片承载Agent的答复结果。此处绑定变量的映射关系，就是绑定Agent的输出中，各个字段分别映射到卡片的哪些输入变量中。完成此处绑定后，运行态的数据关系就确定了。Agent返回的各个字段，按这个界面的绑定关系给卡片的输入变量，而卡片的输入变量与卡片上各个组件的绑定关系，是上面创作卡片时你设置的(x)决定的。有了这两层绑定关系，就可以做到Agent的输出呈现在卡片中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/K1lKyJmaQtyKGzOrewbr6A/zh-cn_image_0000002749045940.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA1B74DAD251CC53A7F1838D287B398497417CD2747EEABF2339A7E2843A55D4 "点击放大")

**提示：** 若修改卡片配置，需要在新版本卡片发布后，在绑卡页面点击"**立即升级** "后**保存**才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/Vbypno8ZR9yjzMV02YDhNg/zh-cn_image_0000002778685031.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=498EDB1A256E8083A9C8F156C1F7B0C59830C0E7E4BB4492B0C7FA0AA1970129 "点击放大")

绑定卡片建议使用真机测试功能进行验证，以手机上的展示效果为准。

