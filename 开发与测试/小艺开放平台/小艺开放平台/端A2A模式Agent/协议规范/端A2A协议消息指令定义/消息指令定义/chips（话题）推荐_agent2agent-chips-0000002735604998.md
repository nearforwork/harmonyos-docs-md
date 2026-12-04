# chips（话题）推荐

Agent chips推荐场景下，小艺感知用户当前所在App，向Agent请求推荐内容，由Agent返回适合当前场景的操作建议。该场景为一次性任务，contextId与会话保持一致，连续请求复用同一contextId。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/rs6vAG16TuSpVRqaLCvCQw/zh-cn_image_0000002765284515.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2D0D78E0972A5E345798A7EB1DC4AFE5D2F1929E79F70A60930E00BC90D0624 "点击放大")

小艺发起推荐请求（小艺发送至Agent）：

```screen
{
   "jsonrpc":"2.0",
   "id":"req-001",
   "method":"PerceptionSuggest",
   "params":{
     "message":{
       "messageId":"msg-001",
       "contextId":"ctx-001",
       "role":"ROLE_USER",
       "parts":[
         {
           "data":{
             "perceptionContext":{
               "foregroundApp":"com.example.app",
               "browserContexts":[],
               "currentScreenContent":{},
               "intentLabels":[]
             }
           }
         }
       ]
     },
     "metadata":{
       "traceId":"trace-7f8a2b3c-0001",
       "agentId":"agent-example-001",
       "appVersion":"12.0.1"
     }
   }
 }
```

Agent返回推荐内容（Agent发送至小艺）：

```screen
{
   "jsonrpc":"2.0",
   "id":"req-001",
   "result":{
     "artifactUpdate":{
       "taskId":"task-001",
       "contextId":"ctx-001",
       "artifact":{
         "artifactId":"art-suggestions-001",
         "parts":[
           {
             "data":{
               "suggestionCandidates":[
                 {
                   "text":"查看最新订单",
                   "reply":"查看最新订单"
                 },
                 {
                   "text":"联系客服",
                   "jump":{
                     "deepLink":{
                       "url":"example://service",
                       "appName":"示例应用",
                       "appPackage":"com.example.app"
                     }
                   }
                 }
               ]
             }
           }
         ]
       },
       "append":false,
       "lastChunk":true
     },
     "metadata":{
       "traceId":"trace-7f8a2b3c-0001",
       "agentId":"agent-example-001",
       "agentVersion":"1.2.0"
     }
   }
 }
```

内容为连续的两帧：

```screen
{
  "jsonrpc":"2.0",
  "id":"req-001",
  "result":{
    "statusUpdate":{
      "taskId":"task-001",
      "contextId":"ctx-001",
      "status":{
        "state":"TASK_STATE_COMPLETED",
        "timestamp":"2026-03-24T10:00:02.000Z"
      }
    },
    "metadata":{
      "traceId":"trace-7f8a2b3c-0001",
      "agentId":"agent-example-001",
      "agentVersion":"1.2.0"
    }
  }
 }
```

