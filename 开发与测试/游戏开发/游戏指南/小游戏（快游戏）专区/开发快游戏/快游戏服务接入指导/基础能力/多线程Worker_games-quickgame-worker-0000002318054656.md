# 多线程Worker

## 场景介绍

游戏默认每16ms刷新一次屏幕，若主线程在16ms内出现耗时任务，将不能及时刷新游戏画面，导致游戏画面不流畅、用户体验不佳，因此建议开发者把**耗时任务** 放置在Worker子线程中运行，这种异步处理方式将大大提高游戏程序的运行流畅度。

## 工作原理

Worker子线程与主线程在执行任务方式、通信方式均采用**异步**方式：

* 执行任务方式：Worker子线程独立于主线程，支持处理主线程中较耗时的任务，但不会阻塞主线程执行任务。
* 通信方式：主线程通知子线程执行耗时任务，Worker子线程任务执行结束后，再把任务完成结果反馈给主线程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/bSvz0-MqRVe0hZxKJm7eoQ/zh-cn_image_0000002366164092.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E408DFE495F48125415398F5AAD7D0E8850EF670ED1B613BAF65BFAA8EFF9B8)

## 可行性评估

快游戏的Worker子线程、主线程与Web Worker存在差异，在能力的体现上对比如下：

|能力|快游戏Worker子线程|快游戏主线程|Web Worker|
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|渲染能力|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/zDGJqxbHTIiT6gkT0nUSlg/zh-cn_image_0000002399803933.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=10D37742A4A61A0CDA0594ED785304F823D4F75712EFE2DE8241B51DF4DBD5A9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/LMYlVsLRSGqmyFFyZYheZg/zh-cn_image_0000002366004216.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DC894213C62BFB4FE0AD2E8DA3152E42E32B452986662554868041DEEF3F947)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/8s4dcPzeTgywX37FUdWPCA/zh-cn_image_0000002399684021.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=31179A7FC5C27666D036F108DC2782BB7FC10D225732BA7EBA5EB098440FA8AD)|
|JS(qg) API|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/oyOz6ENYSQ-3qkcUGp8gKQ/zh-cn_image_0000002366164100.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=3234DC72F7ECE729C25BB6AD306DFC13E412AAA5B24E351D4CB893414392D64E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/GXX2SIanRjqMS-Yp0L9AsA/zh-cn_image_0000002399803937.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C2C7CE4AADF08ED514676A6700148BC839E8B47EB77F2E999C2BE0E62B7EDEF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/vD-xK8E9QsO7Z4IVsOweUA/zh-cn_image_0000002366004220.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=43D178CDB4829DF55C0A87B96237C3CC076CDFEB90B208BA183874746CA794F2)|
|网络I/O|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/Yb-hzil5T2mP7ALf_WJqQQ/zh-cn_image_0000002399684029.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=06A2CCB103EEE44D0E2589E25048A29C27459870270F719ED14607C7886ACF39)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/U986ptlnSqi-ly3r167ChQ/zh-cn_image_0000002366164104.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=B479B0ED8EB67DC2FBF695DC3CD784BF2A69F69A9C1808AF78E7E30021DF9BCF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/kZL58cNDTkGbe5Dta7Cjkg/zh-cn_image_0000002399803941.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=39B8F6E926A8FA130A26363988E9979A88088922260ED4C4B486AEEB027A2354)|
|JS 运行时|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/V_Klwct6RgKHNwElvCG5vg/zh-cn_image_0000002366004228.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=70D7624CDA8D57CEBF42D9BFE7D678004D329E23FD98246ACDA22F68FDD32B66)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/QZAVIu-dTYOcgVR73rNzsA/zh-cn_image_0000002399684033.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=E50E8CC535D43ED4069F134ADDD99A61E129D92C083E2340C36CAD12BBCB393F)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/oxjROv0WSIiw6fxzQf_PyA/zh-cn_image_0000002366164108.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=91160CF15C2DBF5B52B455A072737CC2D49411B1B6B80CE5F8562AFE18938EFA)|
|计时器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/W2bkk-YPQ_2MMAOXHqB-wA/zh-cn_image_0000002399803945.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=59705865EAD97554B7AD244D10F6379C68B7C5A591E7BF88A9D889A3B05C5B2B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/zbiitSwMQdCkE01Hvh3Hug/zh-cn_image_0000002366004232.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=11F73DB52CD7FF3BE2E3623C401BFAA1E69B2C41F223FABC8FFA94D75454EE2D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/2uQdcSmiR9qi_set_1mfzA/zh-cn_image_0000002399684041.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5E0E078BB7635A108D9FAB72A2F8C0B30E43482643C6E13BA65F3DDA1380906)|
|JIT|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/4ij7KB8STNimiudbKwcK0A/zh-cn_image_0000002366164116.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A63A1E2B7E63EFB7296DFF1A7C20EE7172DB769C68FDBC69AD4A8C20B37E5BF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/02BozSW3TTa6fpoGlO6I3A/zh-cn_image_0000002399803949.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ADF7B0794D4C9605C2C23110B65B6B7687C5CBC519932E05C463A5508799B1E)|-|
|引擎能力|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/7wV4bKxhSe-wrXz1yDhMNQ/zh-cn_image_0000002366004236.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=69027071DFF9C063B85B2EAEB0DE95856AB6BD79255A72F2D21663E8CE9A4EB3)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/HHb92Ju9T8-AwO8_6NGzcw/zh-cn_image_0000002399684045.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=16807992BCBBD024FF1E30163273E3A70926B7696E272A57773432BA78363E84)|-|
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

