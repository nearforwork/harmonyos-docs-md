# uniapp框架适配ASCF元服务后，服务直达卡片无法跳转至指定页面

## 问题现象

使用ASCF框架开发的元服务（包括uniapp、Taro等三方框架编译生成的工程，以及直接使用ASCF开发的项目）配置服务直达卡片后，点击卡片未能跳转至预设的目标页面，而是统一回到了元服务首页。

## 定位过程

根据[服务卡片规范](https://developer.huawei.com/consumer/cn/doc/doccenter-distribution/instant-service-card-spec-0000002490360038)中的定义，服务直达卡片的跳转链接需采用JSON字符串格式，其内容对应于want对象的parameters参数。

**关键点分析**

1. 格式要求：链接不是一个普通的URL，而是一个JSON字符串。例如：{"key": "value"}。
2. 作用：这个JSON字符串在元服务被[openAtomicService](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#openatomicservice12)拉起时，会作为want对象的parameters属性传递给元服务。
3. ASCF的限制：ASCF元服务无法自定义解析want参数，框架只认Want.parameters.ascfPara这一个固定key，其对象结构为{ path: string, extraData: object }（path为页面路由，可通过?携带自定义参数）。也就是说，普通元服务里扁平写的{"path": "pages/index/sample"}对ASCF无效，必须再包一层ascfPara。

**问题分析**

"点击卡片跳转到首页而非指定页面"的问题，就是由于这个JSON字符串的格式不正确或内容未能被正确解析导致的。

1. 格式错误：JSON语法错误，如缺少引号、括号不匹配等。
2. 内容缺失：JSON中缺少元服务用于识别目标页面的关键参数（例如，特定的page参数）。

## 分析结论

经检查，问题源于服务直达链接的JSON结构不正确。现有配置{"path": "pages/index/sample"}未能被正确解析，原因在于该路径参数必须封装在ascfPara对象内。正确的格式应为{"ascfPara": {"path": "pages/index/sample"}}。

另有表现完全相同的一种情况需要一并核对：path与元服务内的页面路由不一致、或对应页面不存在时，框架同样会回落到首页。

## 修改建议

服务直达的卡片跳转链接需填在HarmonyOS 开发者中心：点击"开发者管理"，在应用列表中选中有已发布版本的元服务，左侧导航栏选择"服务分发增长 > 服务直达"。跳转链接中的path用的是ASCF页面路由（uniapp工程取根目录pages.json中pages数组里目标页面条目的path；Taro等其他三方框架与直接使用ASCF开发的工程取编译产物ascf/ascf_src/app.json中pages列表里的目标页面路由）。例如目标页面路由为pages/index/sample，则服务直达配置中的直达链接为{"ascfPara": {"path": "pages/index/sample"}}。

请按以下步骤检查并配置服务直达卡片的跳转链接：

1. **定位页面路由**：按开发方式找到目标页面的ASCF路由，uniapp工程查pages.json中pages数组的目标页面条目，Taro等三方框架与直接使用ASCF开发的工程查ascf/ascf_src/app.json中pages列表的目标页面路由。例如：pages/index/sample。
2. **配置跳转参数**：在服务直达配置界面中，跳转链接应设置为一个特定的JSON字符串。该JSON字符串必须以{"ascfPara": {"path": "这里填写在步骤1中找到的页面路径"}}的格式进行配置。
3. **需要携带自定义参数时**：把参数直接拼在path后面，例如{"ascfPara": {"path": "pages/index/sample?id=123"}}；不便于放在路由里的额外数据可放在extraData中，extraData只能在App()的onLaunch、onShow回调中读取。
4. **提交前先本地验证**：在任意应用内调用openAtomicService拉起一次元服务，parameters传与直达链接相同的内容（例如{ ascfPara: { path: 'pages/index/sample' } }），能正常落到目标页面后再提交服务直达配置。

根据上面的例子，完整的跳转链接应设置为{"ascfPara": {"path": "pages/index/sample"}}。

