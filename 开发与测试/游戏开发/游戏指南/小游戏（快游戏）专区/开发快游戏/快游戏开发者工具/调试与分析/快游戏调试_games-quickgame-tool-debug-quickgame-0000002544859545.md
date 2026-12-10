# 快游戏调试

## 前提条件

* 已[获取APP ID](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-enable-account-kit-0000002317894820#section1148753814717)。
* 准备Android 6.0及以上版本的手机设备，同时要求：
  * 设备上已安装最新版本的花瓣轻游客户端，并使用已实名认证的华为账号登录花瓣轻游。
  * 设备已成功连接电脑，具体操作可参考[华为手机如何成功连接电脑](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-developer-mode-0000002351904357)。

## 调试步骤

> 说明
>
> 若运行/调试出现问题，您可以通过工具的本地日志进行定位，工具日志的具体位置请参见[如何查看工具详细的报错日志](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-faq-developer-tool-0000002425133930#section134141449185220)。

1. 打开快游戏开发者工具，与登录花瓣轻游戏相同的华为账号登录快游戏开发者工具。 说明
   >
   > 登录工具的华为账号需和连接设备上的华为账号保持一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/_LhMuiwNQIWwEsBgdhu-MQ/zh-cn_image_0000002544940287.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=3488F8A11391EFCB70ECD54A6FBEFAE8D971C33F49BA19C14BDFC2533F7B01C8)
2. 在工具向导界面点击"打开项目"，打开本地快游戏项目文件夹，并填写快游戏**APP ID** ，点击"确定"。 说明
   >
   > 项目路径中不允许包含中文字符。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/HcWYsDxDR2KDdWZbdhbU5g/zh-cn_image_0000002513340314.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3068D7BF669CCAECC6867A696051885533832039D9C809933D08703374831DA)
3. 若项目没有签名文件，在工具菜单栏选择"工具 > 生成证书"，生成证书文件的具体步骤请参见[生成签名证书](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-tool-sign-0000002351893601)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/yvl0ibviQt-48TsuDgJRUg/zh-cn_image_0000002513180400.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=44FAB2700637AD3E0FCB08C34888B0E876484FDC5C481A03C0651867880A4A18)
4. 确保手机已成功连接后，点击"开始运行"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/4lLif4UKQ5y3YoalVrssOQ/zh-cn_image_0000002544860291.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=08A37FE8FC0922E2A026B03A69ACED4FAF96F45724856628B959F53BCA20D0E3)

5. 在手机投屏上运行快游戏。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/DqAbW3-2SpqW_WyVboF4IQ/zh-cn_image_0000002544940291.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F337DBD1E9FCA74243166E4C095A531A7ABF478DBABE0A9142D2C353EB56E68)

6. 若发现问题，点击"开始调试"，在调试窗口调试并解决问题，详细的代码调试方法请参见[调试方法](#section1125612312118)。
   1. **第一步：设置断点**。您可以在关键代码行的行标处打断点。
   2. **第二步：运行调试**。刷新页面后，点击跟踪按钮开始逐步跟踪代码行，程序会自动停在断点处。
   3. **第三步：查看代码**。每到一处断点，您可以查看此处代码行的执行情况，以此查看出错的精准位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Tl4GCZqbSq6RhqoEvHxFpA/zh-cn_image_0000002513340316.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D1D76935F5453CA3CE5A94BB748E51B64887D1DF3E867C9776242A7D4BD5FB7)
   > 说明
   > * 工具支持分离/融合调试窗口，为了方便您调试代码，建议您分离工具与调试窗口。若要重新融合调试窗口与工具，需要重新点击"开始调试"。
   > * 若adb端口被占用，或者adb版本不兼容工具自带的adb命令时，请参见[如何使用工具自带的adb](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-faq-developer-tool-0000002425133930#section65941620195111)。
   > * 若运行快游戏时正常，但调试快游戏时出现**黑屏**，这是因为花瓣轻游版本与工具版本不匹配。您需要先卸载手机上的花瓣轻游，再点击工具的"开始调试"，待手机上自动安装工具内置的花瓣轻游后即可解决该问题。
7. 点击"停止"结束调试快游戏。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/wqPAWO3vRm--7owUTvcMgg/zh-cn_image_0000002513180402.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=546F58C3854957B1FCB91716FF2E55C0D6ABFFB4E1C8D201572BC2B72BCFD832)

## 调试方法

调试是指在一个脚本中找出并修复错误的过程，它也可以让我们一步步地跟踪代码以查看当前实际运行情况。

### 第一步：设置断点

断点是浏览器调试工具自动暂停执行的地方，在代码断点处，您可以检查当前的变量值，在控制台执行命令等调试操作。步骤如下：

1. 在**Sources** 面板左侧选择页面文件，例如html、js文件后，在中间源码区域点击代码行的行标进行打断点，您可在**Breakpoints** 栏查看所有的断点。 说明
   >
   > 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/2HEV9DqfTbefeFzGJ-5Sew/zh-cn_image_0000002544860293.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=94DD371A88DA6A02470197FB744C4E54218EC6EA9D3DBD32A63EF946AEFDF41C)会打开文件列表的选项卡，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/NeQu1fy9RlCNylM-3uNfpA/zh-cn_image_0000002544940293.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D18979D178E693BD9CD7CAC67EA4404BEB79F1994133CE4CA98F84DA766266F)隐藏资源列表来给源码展示腾出一些空间。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/sWrkAHAVQ9O11mA6diMALw/zh-cn_image_0000002513340318.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFD72854CF1F145B32850C16334C09BC69F53BE273C0DE8C8AA9734A42AB57DF)
2. 您可以在断点的附近写上您自己的调试代码。

### 第二步：运行调试

重新加载页面后，点击**Sources** 面板的调试按钮开始跟踪运行程序，程序会暂停在每一处的断点，在**Call Stack**栏查看当前调用信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/eei5SV6AQxOEr9XD7R3efg/zh-cn_image_0000002513180404.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEC446C17881B6887EDE2405A86704DD2C8C883C84058CE030189AC6EA197EE3)

主要有如下调试按钮：

|按钮|按钮名称|快捷键|使用说明|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------|:--------|:----------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/_tjtV4aoQt2UwIvOIA65eg/zh-cn_image_0000002544860295.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=C11D95ACFA2B9AB2993981B75EA7B31E4014EAA842639FE12C614029EB63792A)|Resume script execution|F8|自动执行下一个断点前的所有代码，并且暂停在断点处。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/FU-5_T5tTKGrY1NJLIAQgw/zh-cn_image_0000002544940295.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E1FFAF409DBF13A5CEAA5D0179B50ADA08ABFA61AFE77F6DFC80ED8C6F310F0)|Step over next function call|F10|和**Step**类似，但会跳过内建的函数，例如alert函数等。若对内建函数的内部执行不感兴趣，您可以点击此按钮。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/_5M3CZKxTbi31mqXinKAwg/zh-cn_image_0000002513340320.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=97D82B949F63B01A76A5D78F899D007E873B06265DA9F3609375DA73AB2D416B)|Step into next function call|F11|和**Step**类似，但会忽略异步函数的异步行为。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/duJAgJp-Sl-__DNU3cRZIA/zh-cn_image_0000002513180406.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=20168C992D61561F73CCDEAACA7DFEB52A339F8DD39811623ED01D40CF0E479A)|Step out of current function|Shift+F11|自动执行当前函数内的剩余代码，并退出当前函数，暂停在调用当前函数的下一行代码。若您偶然进入到一个无关紧要的函数内，想要尽快执行到最后并退出当前函数时，可以点击此按钮。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/w8chyVFSTRaUj7iHk1tlQg/zh-cn_image_0000002544860297.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=54D71A41B40DE57D321A935A0BF84BE17A3D4F30EDFD7ED6E7BDBE3606C6EEB3)|Step|F9|逐步执行代码行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/1Ml0G6kkQCWiFowCUU__Sg/zh-cn_image_0000002544940297.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA501BC6FF0D6714AC401BB0A04CE5535A21AC46EE776AD40B3B0CB42E8E7001)|Deactivate breakpoints|Ctrl+F8|启用/禁用所有断点，这个按钮不会影响程序的执行。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/0AfEJQqFSMynwwKBoYiT6w/zh-cn_image_0000002513340322.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ECF1F8714E87E3338250BE4DC4D9F08F90DD31C2B663D6A5C62D51E76E9DA9C)|-|-|启用/禁用出现错误时自动暂停脚本执行。若我们的脚本因为错误挂掉，启动该功能后重新加载页面，在**Sources**面板查看变量、分析上下文并定位问题。|

### 第三步：查看代码

程序每到一处断点，您可以查看此处的代码执行情况，您可以在**Sources** 面板右侧、或在**Console**面板进行查看：

* **方式一** ：在**Sources** 面板右侧区域监测代码运行情况：
  * **Watch**栏，显示任意表达式的当前值。点击右上角"+"，输入一个表达式后，调试器将显示它的值，并在执行过程中自动重新计算该表达式。
  * **Breakpoints**栏，显示当前暂停的断点处。
  * **Call Stack**栏，显示当前调用的函数名。若没有函数名，将显示（anonymous）。若点击一个堆栈项，调试器将跳到对应的代码处，还可以查看其所有变量。
  * **Scope** 栏：
    * Local：显示当前函数中的变量，同时变量和变量值也会高亮显示在源码区域中。
    * Global：显示不在任何函数中的全局变量。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/MM1iC6t2Scar_OeH5U5r6g/zh-cn_image_0000002513180408.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEFF9D9548B9FDA082A74FE2B16EF3FF2348D7BF72BF19A5A538E999F70789DE)
* **方式二** ：按下Esc，下方会出现**Console** 面板。我们可以查询当前语句的变量值，执行结果显示在下一行。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/u2fw20GrSn-0qaTr8NO_iw/zh-cn_image_0000002544860299.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A6D0EBCA82ECA11CE9B23407A63EF6C7DB6541C1CBC916E0FC2D0BA078C886D)

## 申请权限控制

若期望严格限制调试快游戏的华为账号范围，您可以向华为工作人员发送如下邮件，仅限指定的华为账号可在**快游戏开发者工具**中调试对应的快游戏，其它开发者的华为账号将无法调试。

|邮件标题|在**快游戏开发者工具** 中限制华为账号**调试**对应的快游戏|
|----|-------------------------------------------------|
|邮件内容|* 团队账号中主账号的Developer ID。 * 快游戏APP ID。 * 快游戏名称。|
|邮箱地址|[minigame@huawei.com](mailto:minigame@huawei.com)|

> 说明
>
> 若团队账号的主账号拥有调试快游戏的权限，主账号可为团队中的成员账号添加调试权限。

