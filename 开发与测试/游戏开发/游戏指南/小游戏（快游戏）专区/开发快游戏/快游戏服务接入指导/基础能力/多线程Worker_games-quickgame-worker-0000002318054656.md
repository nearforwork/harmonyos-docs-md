# 多线程Worker

## 场景介绍

游戏默认每16ms刷新一次屏幕，若主线程在16ms内出现耗时任务，将不能及时刷新游戏画面，导致游戏画面不流畅、用户体验不佳，因此建议开发者把**耗时任务** 放置在Worker子线程中运行，这种异步处理方式将大大提高游戏程序的运行流畅度。

## 工作原理

Worker子线程与主线程在执行任务方式、通信方式均采用**异步**方式：

* 执行任务方式：Worker子线程独立于主线程，支持处理主线程中较耗时的任务，但不会阻塞主线程执行任务。
* 通信方式：主线程通知子线程执行耗时任务，Worker子线程任务执行结束后，再把任务完成结果反馈给主线程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/bSvz0-MqRVe0hZxKJm7eoQ/zh-cn_image_0000002366164092.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=94033762D5492B08CE85C1632808E56562B25A888695EDD413FF9D830D1C7353)

## 可行性评估

快游戏的Worker子线程、主线程与Web Worker存在差异，在能力的体现上对比如下：

|能力|快游戏Worker子线程|快游戏主线程|Web Worker|
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|渲染能力|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/zDGJqxbHTIiT6gkT0nUSlg/zh-cn_image_0000002399803933.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=4150BC08396270CD60FAA651ACD09B208AF46051D0B6367EDF7F08A6BF498D84)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/LMYlVsLRSGqmyFFyZYheZg/zh-cn_image_0000002366004216.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=93DF565FF496778ACC87A2363CAC27F1062C91B1D406F7ACC6500FB0F90ED75A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/8s4dcPzeTgywX37FUdWPCA/zh-cn_image_0000002399684021.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AF678AB2F869611AD5C68E11536A8DB4D8660EA9CF9D28C489DD854534341C9)|
|JS(qg) API|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/oyOz6ENYSQ-3qkcUGp8gKQ/zh-cn_image_0000002366164100.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=F726A253212051358C8BDC3D067029599110950E26498D1350BE9258D6E7F3C4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/GXX2SIanRjqMS-Yp0L9AsA/zh-cn_image_0000002399803937.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=03335A5BC5927A5120A983C7569096126919F5F776DBD29A977AA524C2273C75)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/vD-xK8E9QsO7Z4IVsOweUA/zh-cn_image_0000002366004220.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=018EC616EE1B20FD2E80DC97E24C5DAA77F65362F5ADB2E2A2558D8A84324A66)|
|网络I/O|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/Yb-hzil5T2mP7ALf_WJqQQ/zh-cn_image_0000002399684029.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=7659133EA8F8AE16EE0ECB40380CAE36997C571FE25D4CC73F95D122992CC88A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/U986ptlnSqi-ly3r167ChQ/zh-cn_image_0000002366164104.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B46FAB0C8BE8CABE63761CF98A68CA33B1C680C74EAC23AFAF41A0479CF87A4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/kZL58cNDTkGbe5Dta7Cjkg/zh-cn_image_0000002399803941.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=B16923CF58E338939182FE9DABEBF909429E74A56D696CD6C425D476672A13DE)|
|JS 运行时|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/V_Klwct6RgKHNwElvCG5vg/zh-cn_image_0000002366004228.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=C25725433F3D565236484B915EC99512B4A591AC240DE85B465C499A22857F07)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/QZAVIu-dTYOcgVR73rNzsA/zh-cn_image_0000002399684033.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AFF7FA1CAD56171F00E20D90861D2C8C525A92073C10D877F35CA376503954E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/oxjROv0WSIiw6fxzQf_PyA/zh-cn_image_0000002366164108.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=869C30592C3943E5F3E4C90B931193457AB25DDD1EF22AC6DD1481B1DB6F702C)|
|计时器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/W2bkk-YPQ_2MMAOXHqB-wA/zh-cn_image_0000002399803945.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=8945F48B5E14106DA5128197F274983FEF18C99751CC68F11E4D1D2279964A07)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/zbiitSwMQdCkE01Hvh3Hug/zh-cn_image_0000002366004232.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=343B33B95B2FEB74025D9D97E358D46F0B375AF8F91799626EA69756F5C5CB6B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/2uQdcSmiR9qi_set_1mfzA/zh-cn_image_0000002399684041.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED0D00D34EF909CDD32E6E70ECDDA9F402D707E35E2AD96FEACFF913858EDCC2)|
|JIT|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/4ij7KB8STNimiudbKwcK0A/zh-cn_image_0000002366164116.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=345C7A27E55CA6036C78F634EFBF06BC1E6321522B5DEB4FB25C18632D471056)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/02BozSW3TTa6fpoGlO6I3A/zh-cn_image_0000002399803949.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F88287F2FFC37912F57DE3BF75E148DECF4BE5E3F4E7F839DB07CE1E8077C42)|-|
|引擎能力|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/7wV4bKxhSe-wrXz1yDhMNQ/zh-cn_image_0000002366004236.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=57247F598B40CC9A0EE6A5CC126751EF450F71EC4FF81578CE7BEF3A97E2190B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/HHb92Ju9T8-AwO8_6NGzcw/zh-cn_image_0000002399684045.png?HW-CC-KV=V1&HW-CC-Date=20261228T014033Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FA866A552E7F5667B05166D9BBCDC80B64550BB9935546300E151D80040D61A)|-|
|并发数量|不能超过1个|-|无限制|
|线程通信数据传输方式|结构化克隆|-|结构化克隆/可转移对象|
|线程通信数据传输类型|JS对象类型及基本类型|-|JS对象类型及基本类型|

## 开发步骤

1. 在快游戏目录下新建Worker脚本文件。示例如下：

   ```screen
   workers/index.js
   ```

   添加文件后的目录结构示例如下：

   ```screen
   ├── game.js 
   ├── manifest.json 
   └── workers      // 存放Worker脚本的目录，支持放置JS文件，例如Worker脚本及其require脚本；不支持放置图片、视频等静态文件。     
         └── index.js 
   ```

2. 在manifest.json文件中配置Worker脚本的路径。

   ```screen
   {
     "workers": {
       "path": "workers",  // 必选，指定Worker脚本的相对路径
     }
   }
   ```

3. （可选）目前仅支持同时存在**1** 个Worker子线程。若存在已创建且未销毁的Worker子线程，您需先在主线程中调用[Worker.terminate](https://developer.huawei.com/consumer/cn/doc/games-references/games-api-quickgame-runtime-worker-0000002366156880#section135891211462)结束之前的Worker子线程。

   ```screen
   worker.terminate()
   ```

4. 调用[qg.createWorker](https://developer.huawei.com/consumer/cn/doc/games-references/games-api-quickgame-runtime-worker-0000002366156880#section95225429541)，在主线程中创建新的Worker子线程。

   ```screen
   const worker = qg.createWorker('workers/index.js')
   ```

5. 在主线程或Worker子线程中发送消息。 说明
   >
   > Worker子线程不支持qg开头的快游戏API接口。

   ```screen
   // 主线程向Worker线程发送消息
   // worker是主线程调用qg.createWorker接口返回的对象
   worker.postMessage({
     msg: 'hello from main'
   })

   // Worker线程向主线程发送消息
   // 在Worker子线程中，worker是全局变量
   worker.postMessage({
     msg: 'hello from worker'
   })
   ```

6. 在主线程或Worker子线程中接收消息。

   ```screen
   // 主线程接收Worker线程发送的消息
   // worker是主线程调用qg.createWorker接口返回的对象
   worker.onMessage((message) => {
     console.log(`received message from worker: ${message}`)
   })

   // Worker线程接收主线程发送的消息
   // 在Worker子线程中，worker是全局变量
   worker.onMessage((message) => {
     console.log(`received message from main: ${message}`)
   })
   ```

