# attach启动调试

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 约束与限制

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示"**所选进程与当前项目的包名不匹配！** "，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/4TawAGa3Sna4ZjAWYBe5hA/zh-cn_image_0000002810326960.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CC2D7F418ABF842024AC4F3CC0A600E48A4942CA6B774879B1BBCA77C5A05DC)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/EGaJ-2fHR6SehiKTyL79dw/zh-cn_image_0000002838366895.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=267B29B4655B495E3AFA7237941BB9C9316A0CBC06E8582162C2CA45099638D3)

2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/wxchbbJ6R72ZHrOI8kH7MA/zh-cn_image_0000002810326966.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E454730F5D08CA9B722878B0EF660CFFEFA883EA1C061540A77663298CCE57C7)
3. 选择需要使用的调试配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/LItJlGOySNqO6TP542RaEw/zh-cn_image_0000002838446909.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CC2A31027B8FF309BE94B88646A57D5C123C50368D8B7F757246517BE0AE0BA)

4. 选择好调试配置进行附加调试后，**调试类型** 不可改变，只可在**运行/调试配置** 界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/NJFLi7brQxajxwwpE9gW0w/zh-cn_image_0000002810166976.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=733037135B83DD74001C7413B82F62DF27CE45182FED8F74C97C6972F445A469)
5. 点击**确定** 开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/gTmbNnJbQN2S5HQqT2j6jA/zh-cn_image_0000002838366901.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=13B810274F050B3F0348C68EFCFAEFF372E6AF1BF1293196995E8AD2B607C141)

