# 进入页面后，页面内容抖动

## 问题现象

进入Web页面后，页面内容先上移后下移，造成视觉上页面内容抖动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/vVMiyr74RaGst5ZvO8cx0g/zh-cn_image_0000002629059044.png?HW-CC-KV=V1&HW-CC-Date=20261225T062435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FC16BA0ECFEC6FDC3E3495C1BD78B8AEFA143313E4260A17D0166D863E00780 "点击放大")

## 背景知识

* 在H5页面中，如果需要定时执行某些操作（如轮询数据、更新界面、动画等），可以使用JavaScript提供的两个核心定时器函数：
  * setTimeout()：在指定时间后执行一次函数。
  * setInterval()：每隔一定时间重复执行函数。
* 在H5页面中，display属性设置为hidden可实现不显示组件。

## 问题定位

查看该H5页面的设置，该页面使用setTimeout在数据为空时不显示该组件。

```screen
<head>
    <link rel="stylesheet" type="text/css" href="./css/index.css">
    <meta charset="UTF-8">
    <style>
        body {
          font-size: 18px;
          height: 100%;
          width: 100%;
          padding: 30px;
        }

        .hidden {
          display: none;
        }
    </style>
</head>
<body>
<div id="contentA" class="hidden" style="height: 60px;width:100%;font-size: 30px;">
    <h1 id="displayName"></h1>
</div>
<div style="height: 80px;width:100%;font-size: 50px;margin-top:20px;">
    青青园中葵，朝露待日晞。
    阳春布德泽，万物生光辉。
    常恐秋节至，焜黄华叶衰。
    百川东到海，何时复西归？
    少壮不努力，老大徒伤悲。
</div>
<script>
    let name = null;
    document.getElementById("displayName").textContent = name;
    document.getElementById("contentA").classList.remove("hidden");

    // 0.1秒后若没有获取到数据则不显示组件
    setTimeout(() => {
        if(name==null){
            document.getElementById("contentA").classList.add("hidden");
        }
      }, 100);

  // 模拟加载数据
    setTimeout(() => {
        name = "汉乐府";
        document.getElementById("contentA").classList.remove("hidden");
        document.getElementById("displayName").textContent = "作者：" + name;
      }, 500);
</script>
</body>
```

## 分析结论

H5页面设置了在数据为空时不显示该组件，且数据获取的等待时间过短，导致未在规定时间内获取到数据时该组件进行隐藏，下方内容上移。而加载到数据后显示该组件，下方内容下移，从而造成页面内容抖动。

## 修改建议

* 方案一：删除在数据为空时不显示该组件的设置。

  ```screen
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebVideo {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Stack() {
        Web({ src: $rawfile('text1.html'), controller: this.controller })
          .height('100%')
          .width('100%')
          .fileAccess(true)
          .geolocationAccess(false)
      }
      .height('100%')
      .width('100%');
    }
  }
  ```

  src/main/resources/rawfile/text1.html：

  ```screen
  <head>
      <link rel="stylesheet" type="text/css" href="./css/index.css">
      <meta charset="UTF-8">
      <style>
          body {
            font-size: 18px;
            height: 100%;
            width: 100%;
            padding: 30px;
          }
      </style>
  </head>
  <body>
  <div id="contentA" class="hidden" style="height: 60px;width:100%;font-size: 30px;">
      <h1 id="displayName"></h1>
  </div>
  <div style="height: 80px;width:100%;font-size: 50px;margin-top:20px;">
      青青园中葵，朝露待日晞。
      阳春布德泽，万物生光辉。
      常恐秋节至，焜黄华叶衰。
      百川东到海，何时复西归？
      少壮不努力，老大徒伤悲。
  </div>
  <script>
      let name = null;
      document.getElementById("displayName").textContent = name;

     // 模拟加载数据
      setTimeout(() => {
          name = "汉乐府"
          document.getElementById("displayName").textContent = "作者：" + name;
        }, 500);
  </script>
  </body>
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/EskykdyBRC6_Q1Md7hXeBA/zh-cn_image_0000002659258347.png?HW-CC-KV=V1&HW-CC-Date=20261225T062435Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD336860DED86A6D43815F005FA525D0414155A747681F6224D3154B722022B "点击放大")
* 方案二：延长数据获取的等待时间。

  ```screen
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebVideo {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Stack() {
        Web({ src: $rawfile('text2.html'), controller: this.controller })
          .height('100%')
          .width('100%')
          .fileAccess(true)
          .geolocationAccess(false)
      }
      .height('100%')
      .width('100%');
    }
  }
  ```

  src/main/resources/rawfile/text2.html：

  ```screen
  <head>
      <link rel="stylesheet" type="text/css" href="./css/index.css">
      <meta charset="UTF-8">
      <style>
          body {
            font-size: 18px;
            height: 100%;
            width: 100%;
            padding: 30px;
          }

          .hidden {
            display: none;
          }
      </style>
  </head>
  <body>
  <div id="contentA" class="hidden" style="height: 60px;width:100%;font-size: 30px;">
      <h1 id="displayName"></h1>
  </div>
  <div style="height: 80px;width:100%;font-size: 50px;margin-top:20px;">
      青青园中葵，朝露待日晞。
      阳春布德泽，万物生光辉。
      常恐秋节至，焜黄华叶衰。
      百川东到海，何时复西归？
      少壮不努力，老大徒伤悲。
  </div>
  <script>
      let name = null;
      document.getElementById("displayName").textContent = name;
      document.getElementById("contentA").classList.remove("hidden");

     // 1秒后若没有获取到数据则不显示组件
      setTimeout(() => {
          if(name==null){
              document.getElementById("contentA").classList.add("hidden");
          }
        }, 1000);

     // 模拟加载数据
      setTimeout(() => {
          name = "汉乐府";
          document.getElementById("contentA").classList.remove("hidden");
          document.getElementById("displayName").textContent = "作者：" + name;
        }, 500);
  </script>
  </body>
  ```

  效果图如下：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/G39R0tZtT3mCXjnC_2e_aQ/zh-cn_image_0000002628899128.png?HW-CC-KV=V1&HW-CC-Date=20261225T062435Z&HW-CC-Expire=31536000000&HW-CC-Sign=872674E7DC38E4DCA072951EDEF1684A0AC3CBBC25363844CEF71A4C8E0659DD "点击放大")

