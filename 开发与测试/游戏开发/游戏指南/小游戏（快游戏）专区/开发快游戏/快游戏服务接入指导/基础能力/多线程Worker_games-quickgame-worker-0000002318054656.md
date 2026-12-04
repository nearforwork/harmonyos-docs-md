# 多线程Worker

## 场景介绍

游戏默认每16ms刷新一次屏幕，若主线程在16ms内出现耗时任务，将不能及时刷新游戏画面，导致游戏画面不流畅、用户体验不佳，因此建议开发者把**耗时任务** 放置在Worker子线程中运行，这种异步处理方式将大大提高游戏程序的运行流畅度。

## 工作原理

Worker子线程与主线程在执行任务方式、通信方式均采用**异步**方式：

* 执行任务方式：Worker子线程独立于主线程，支持处理主线程中较耗时的任务，但不会阻塞主线程执行任务。
* 通信方式：主线程通知子线程执行耗时任务，Worker子线程任务执行结束后，再把任务完成结果反馈给主线程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/bSvz0-MqRVe0hZxKJm7eoQ/zh-cn_image_0000002366164092.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A94FE9E00E1304E4E7AC25883291D69749785AEC96086BE336C65796A610347)

## 可行性评估

快游戏的Worker子线程、主线程与Web Worker存在差异，在能力的体现上对比如下：

|能力|快游戏Worker子线程|快游戏主线程|Web Worker|
|:---------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|渲染能力|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/zDGJqxbHTIiT6gkT0nUSlg/zh-cn_image_0000002399803933.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=7717799C5A8462C24B121A145E6F4BE0FE445DF16DF2BBCBE074452FA653C011)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/LMYlVsLRSGqmyFFyZYheZg/zh-cn_image_0000002366004216.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA8E26F0E9D2E42D41B4BFF8CFEBA19F2852640A6BEB90D168C433CDC3C3DED4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/8s4dcPzeTgywX37FUdWPCA/zh-cn_image_0000002399684021.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=B995535F2970D949AE2959EE4BB317D8F62B5D9CEEF9EDA371221AE36755BF9C)|
|JS(qg) API|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/oyOz6ENYSQ-3qkcUGp8gKQ/zh-cn_image_0000002366164100.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C49FF4C3E9DF4E1C6967B9024AF592201B97BAD4D1C6E4CDEA88352FFE06281)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/GXX2SIanRjqMS-Yp0L9AsA/zh-cn_image_0000002399803937.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFD607C410C8670B10FC16FEDE6E5CA13C2037CC310CFCE16CE937EBE8217C98)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/vD-xK8E9QsO7Z4IVsOweUA/zh-cn_image_0000002366004220.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CEEF18E3DEC0163068C3E6EF59817C8192088AE4C237D6EF792D8EEE783841F)|
|网络I/O|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/Yb-hzil5T2mP7ALf_WJqQQ/zh-cn_image_0000002399684029.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=1918C7DDD38E389E9A112A1F6B5D735B8349CD8E4D31AD0BBB9E981C8E1F5447)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/U986ptlnSqi-ly3r167ChQ/zh-cn_image_0000002366164104.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=461C03856848B4C3F2F92EC05A92F0FE99BA0720E42C8268751335DF790DC9E0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/kZL58cNDTkGbe5Dta7Cjkg/zh-cn_image_0000002399803941.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=18F120D6C525FE1585C997C7C94763A320BD738A261E860800D18B78F0229CCE)|
|JS 运行时|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/V_Klwct6RgKHNwElvCG5vg/zh-cn_image_0000002366004228.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=456BE21367EA3A36EBEE3FC833D2151DC9A06C891E80321E2D40D699BB56E1B9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/QZAVIu-dTYOcgVR73rNzsA/zh-cn_image_0000002399684033.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DE3FA5F98663523160019812F5DA7A27B366B492DE5549E1C5820C4F6500D5D)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/oxjROv0WSIiw6fxzQf_PyA/zh-cn_image_0000002366164108.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC5F8940DC77D8E68063D0C5E18961865F754639977B382409896B795765B5D7)|
|计时器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/W2bkk-YPQ_2MMAOXHqB-wA/zh-cn_image_0000002399803945.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=3605A97EDC33A0CC016321F576F8404CC1427777960E60E92FF236DF2E66C715)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/zbiitSwMQdCkE01Hvh3Hug/zh-cn_image_0000002366004232.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D862EAA3DCDABE8DD3D74859499AD32E1D9A00EC739B7622B8B3008246E8E7)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/2uQdcSmiR9qi_set_1mfzA/zh-cn_image_0000002399684041.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=059084E231C0A6B853E1694A86E5938D6E8FC751CE9328DA0D1EDE1AD2ED1A62)|
|JIT|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/4ij7KB8STNimiudbKwcK0A/zh-cn_image_0000002366164116.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=10DE176A84216E50D04BB380D5FE2B409AE3004B48311C45191AC86E7BE1BCF6)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/02BozSW3TTa6fpoGlO6I3A/zh-cn_image_0000002399803949.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A38F12497F6A5842983FFD3B5D4BC9DEE03033D85DD332C6D0E611FE0BF05F8)|-|
|引擎能力|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/7wV4bKxhSe-wrXz1yDhMNQ/zh-cn_image_0000002366004236.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3CDFC0C8B4E9AD44058933F8A8489AE2372C73C25E671215636CB2E64B01F79)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/HHb92Ju9T8-AwO8_6NGzcw/zh-cn_image_0000002399684045.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFE4F70B12E8AFBFFD239649B6E7514530D888BF935CDE0B51D3DBFFD8268962)|-|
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

