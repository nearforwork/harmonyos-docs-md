# 如何解决Hypium测试用例转换为测试服务包时py_file字段获取为空的问题

## 问题现象

[DevEco Testing Hypium](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section16890204264419)框架里测试套件生成测试服务包失败，提示"***.json文件py_file字段获取为空"，测试套件配置文件中该如何配置该字段？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/WoeAtaZ2THqoaCK_lr6CiQ/zh-cn_image_0000002661534691.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=24285EA0E8D19A6CEFE7AFA0A7FB050CD54F19877FF9366C99688BAA90BCCBA4 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/UiVsv0s0TeOpHl0KVP7nlg/zh-cn_image_0000002631175564.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=B798C0EBB3826F9E0767BF7D7BA6E6B19818B5E12A114199613A1FBEE75F17C8 "点击放大")

## 背景知识

* [回归测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/other-test#section12324184817324)的测试对象为应用的核心功能，用户可将应用核心功能的测试用例构建成多个可执行测试包，每个测试包中仅包含单个测试用例，便于观察到核心功能的每个小功能点的质量。
* 测试执行前需先构建测试包，用户利用python的setuptools工具在工程根目录下构建setup-regression.py以及MANIFEST.in文件，setup-regression.py文件中声明用例，MANIFEST.in文件中声明脚本执行过程中需要用到的aw包、config文件夹下的配置文件及其他的资源文件。

## 问题定位

由于回归测试生成的可执行测试包中仅支持单用例（即单个json文件和json中指定的用例文件），根据报错信息需要检查setup-regression.py配置的单条用例xx.json文件py_file字段是否存在或者是否为空。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/lOOJI702QrOdFqrAEvvvOw/zh-cn_image_0000002661414977.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=C189EC4F0AE14E5989D458C799BEB0B10212E650CC9A695CA36897409399B9D5 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/mnQTbGb_SMKVcsvBIH77fQ/zh-cn_image_0000002661414983.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=32B640BD1FE34DAAA5019608083668BBCAEB3FA92C28716C1407DC448E5EAF64 "点击放大")

## 分析结论

当用户在setup-regression.py文件中指定打包的json文件中未声明对应的用例py文件，会出现该提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/JYo7YCZ2SqKLulFjdqQZOg/zh-cn_image_0000002631175908.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=33062DC084070A60B09AE0626B05640A140C554BA2B272402BF2E94CD2E5A6A6 "点击放大")

## 修改建议

回归测试生成的可执行测试包相关配置需要配置正确，若用例是测试套件路径配置示例如下：

* 用例xx.json文件需要包含py_file字段； ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/f4SBz05jRXmlS6pBfMTPGw/zh-cn_image_0000002661415301.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=697E55B3343299EA020A97551D51F541B5244849CB2BF28B9900A3825CBA82EA "点击放大")

* setup-regression.py文件示例； ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/rOOd9fgnRLqGU9JlRHOO9A/zh-cn_image_0000002631336454.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9FF8940269638F515F084F1CF67CAF9AD4F1DD2452D18CDF795982A476A6C2F "点击放大")

* MANIFEST.in文件示例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/N2JNAkHeRxmCx0qPP4G7Tg/zh-cn_image_0000002631336616.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6A868E377EB6D6024898A532FD0A80AA96BD99DE2E8329B2C99A397656A1A64 "点击放大")

## 常见FAQ

Q：生成可执行测试包时报错提示"测试套生成失败，请检查setup-regression.py文件后重试"如何解决？

A：请检测setup-regression.py文件写法，使用python setup-regression.py sdist--formats=zip进行本地自验证，验证通过后再利用插件出包。

Q：setup-regression.py文件无问题，但Hypium插件构建测试套件不成功，提示"测试套生成失败，请检查setup-regression.py文件后重试"如何解决？

A：请更新setuptools版本，可以先python -m pip install --upgrade pip更新pip，再使用命令pip install --upgrade setuptools升级setuptools。

Q：生成可执行测试包时报错提示"xxx.py文件不存在，请检查json文件是否填写正确！"如何解决？

A：当指定待打包的json文件中指定的py用例文件不存在，会出现该报错，请检查json文件中指定的py文件是否存在。

