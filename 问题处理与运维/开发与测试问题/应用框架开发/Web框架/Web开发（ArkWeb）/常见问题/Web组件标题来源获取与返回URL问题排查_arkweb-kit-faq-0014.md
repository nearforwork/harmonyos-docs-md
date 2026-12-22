# Web组件标题来源获取与返回URL问题排查

**Q：Web组件加载网页可以通过什么方式获取网页的标题？**

**A：** 根据场景，获取网页标题有以下三种方式：

* 如果当前网页标题发生了改变，可以在onTitleReceive事件中直接获取；
* 如果是正常网页加载，可以在[onPageEnd](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-basic-components-web-events#onpageend)中使用getTitle获取网页的标题；
* 通过[runJavaScript](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-webview-webviewcontroller#runjavascript)执行JavaScript代码来获取文档的标题。示例代码如下：

  ```ts
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct Index {
    wController: webview.WebviewController = new webview.WebviewController();
    @State url: string = 'xxx'; // 实际场景请替换为可访问地址

    build() {
      Column() {
        Column() {
          Web({ src: this.url, controller: this.wController })
            .geolocationAccess(false)
            .fileAccess(true)
            .javaScriptAccess(true)
            .domStorageAccess(true) // 设置是否开启文档对象模型存储接口（DOM Storage API）权限，默认未开启。
            .overviewModeAccess(true)
            .verticalScrollBarAccess(false)
            .onTitleReceive((event) => {
              if (event) {
                // 方式一：在onTitleReceive回调中获取标题，只有当网页标题发生变化时触发
                console.info(`onTitleReceive title: ${event.title}`);
              }
            })
            .onPageEnd(() => {
              // 方式二：在onPageEnd回调中使用getTitle获取标题
              console.info('onPageEnd title：', this.wController.getTitle());
              // 方式三：通过runJavaScript执行JavaScript脚本获取标题
              // 异步执行JavaScript脚本，并通过回调方式返回脚本执行的结果
              this.wController.runJavaScript('document.title', (error, result) => {
                if (error) {
                  console.error(`Failed to get title. Code is ${error.code}, message is ${error.message}`);
                } else {
                  console.info('Page title:', result);
                }
              });
            });
        }
        .width('100%')
        .height('100%');
      };
    }
  }
  ```

**Q：onTitleReceive或者是通过getTitle获取标题为什么返回的是URL？**

**A：**如果加载的页面未设置title元素来指定标题，Web组件将基于URL生成标题并返回给应用程序。

