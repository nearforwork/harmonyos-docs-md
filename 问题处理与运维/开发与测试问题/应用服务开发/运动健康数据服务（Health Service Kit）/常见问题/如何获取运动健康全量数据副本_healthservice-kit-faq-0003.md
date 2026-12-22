# 如何获取运动健康全量数据副本

**Q：基于HarmonyOS设备已经采集到的运动健康数据，如何获取到全量数据副本并导出为CSV或JSON格式？**

**A：**获取方式如下：

* 参考官网[指导开发者如何帮助最终用户实现对数据的控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-personal-data-processing#指导开发者如何帮助最终用户实现对数据的控制)：开发者通过华为运动健康服务API，可以通过数据访问接口获取用户数据，为用户提供数据导出服务，具体方法见[healthStore.readData](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/health-api-healthstore-lite#healthstorereaddata)，详细使用请参见[运动健康采样数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-samplepoint-manage)开发指导。
* 部分运动数据可以在华为运动健康APP中直接导出，更完整的数据需要前往[隐私中心](https://privacy.consumer.huawei.com/tool?lang=zh-cn&themeName=blue)申请获取，通过隐私中心申请运动健康数据副本获取步骤如下：

1. 登录网站隐私中心，扫码或登录华为运动健康账号；
2. 选择"获取您的隐私副本"并输入验证码进行身份验证；
3. 待审核通过后会收到短信/邮件通知，再次登录页面，选择"运动健康"下载数据副本。

