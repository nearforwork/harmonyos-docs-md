# 输入文件设置

用于配置Agent接收用户输入文件（图片/文档）的能力。

**照片设置**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/gG53kHN9SuGZvGsH-PDIQA/zh-cn_image_0000002775790241.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D06D5319DD1498CC689567F820645A30809FCB1AC3E4DBF9CDB2C83BC4A0035F "点击放大")

**支持上传照片**：开启后，用户可发送本地图片。支持格式：JPEG、JPG、PNG、BMP、WEBP。

**支持拍摄**：开启后，用户可使用相机实时拍摄并发送。（注：该功能不支持在网页调试，需在真机上体验。）

**发送方式**：

* **直接发送**：用户选择照片后立即发送。
* **进待发送区发送**：用户可将照片放入待发送区，与文本等内容组合后一起发送。

**照片快捷指令配置**：可为待发送区的图片配置预设的快捷指令，方便用户快速发起特定对话。

**文件设置**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/50YgvVsuTk2B591JQ6Ux0Q/zh-cn_image_0000002746111092.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DF53B8EFB4C2187DEF8E5A82D7E4D339B9A2B8195A296FC4AC4034A37D5E1F3 "点击放大")

* **支持上传文件**：开启后，用户可发送本地文档。支持格式：pdf、doc、docx、txt、ppt、pptx、xlsx、xls。
* **发送方式**：支持"直接发送"或"进待发送区发送"，逻辑与照片设置相同。
* **文件快捷指令配置**：可为待发送区的文件配置预设的快捷指令。

小艺APP内用户使用该Agent时的效果如下，可发送图片和文字。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/6lq4mKUYTJGGJFjTB6Ashw/zh-cn_image_0000002778685675.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=14EADEF096BB758E378561B32C8C17BBC3B4893A13C47F13C24146B82BC92AE7 "点击放大")

小艺发给Agent Server的报文示例如下，详细的报文格式见[发起会话](https://developer.huawei.com/consumer/cn/doc/service/message-stream-0000002763022677)

```screen
{
  "conversationId": "66ab2b954ca241c89efe48882adf16db",
  "deviceId": "0181ec2d-cea6-793b-ab22-e974ab724c03",
  "id": "ff208583-1af3-4db1-91e7-2280eb8992f7&1&4a3c&0",
  "jsonrpc": "2.0",
  "method": "message/stream",
  "params": {
    "id": "ff208583-1af3-4db1-91e7-2280eb8992f7&1&4a3c&0",
    "message": {
      "kind": "message",
      "messageId": "ff208583-1af3-4db1-91e7-2280eb8992f7&1&4a3c&0",
      "parts": [
        {
          "kind": "text",
          "text": "查明天南京的天气"
        },
        {
          "file": {
            "name": "7148139e-3fc8-497f-8c9b-aa1d3d4fc03b.jpg",
            "fileId": "8f9cdb96-5729-42cd-aee8-369325ca70c8",
            "uri": "https://******",
            "mimeType": "image/jpeg"
          },
          "kind": "file"
        }
      ],
      "role": "user"
    },
    "sessionId": "66ab2b954ca241c89efe48882adf16db"
  },
  "sessionId": "ff208583-1af3-4db1-91e7-2280eb8992f7"
}
```

