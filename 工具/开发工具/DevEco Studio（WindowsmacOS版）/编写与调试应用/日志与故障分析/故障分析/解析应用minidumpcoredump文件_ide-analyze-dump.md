# 解析应用minidump/coredump文件

从26.0.0版本开始，DevEco Studio支持对应用minidump/coredump文件进行解析，展示堆栈信息，帮助开发者快速定位问题。

## 获取dump文件

* minidump文件：获取方式请参考[OH_HiAppEvent_SetEventConfig接口说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiappevent-watcher-crash-events#oh_hiappevent_seteventconfig接口说明)。
* coredump文件
  1. 应用需要在module.json5中配置[ohos.permission.ALLOW_COREDUMP权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionallow_coredump)，配置方式请参考[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)。
  2. 在2in1设备的任务管理器中右键应用进程，选择**创建转储文件** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/J9iCpuGuRee5gruuyTwVog/zh-cn_image_0000002838712185.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D3C0E2B4E2206911BBE341A26293B3CFB56E15BD13ABE73BB0D7BC6137E19F)

  3. 创建成功后，会提示coredump文件的保存位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/spAR8BX_S1KtKbTmlRDOwg/zh-cn_image_0000002838592163.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=D79461EFD41D537C977B91D3A5326C945F6CD3803C9332B2E643EE8468A5DD1D)

## 解析dump文件

1. 打开DevEco Studio的**Log** 窗口，点击**AnalyzeDump** 页签打开界面，选择要解析的dump文件和带调试信息的so目录（默认是模块下的build/{product}/intermediates/libs/{target}/{abi}，其中product和target默认是default，{abi}是设备CPU架构类型，如arm64-v8a），点击**Start Analyze** 开始解析。 说明
   >
   > 应用产生的dump，需要借助同一次构建生成的so文件中的符号信息才能解析。若使用源码变更后重新构建生成的so目录，可能会因符号不一致导致解析结果不准确或解析失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/WS0n766dQNacLP_gOVrqlg/zh-cn_image_0000002810592252.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD3A4CE9456C0453F8157128390373F7E39A16DC6902D7871F707F80213DA1FC)
2. 等待解析成功后，默认会展示异常线程和对应的堆栈，展开堆栈可查看变量信息，支持切换查看不同线程的堆栈，点击堆栈中的超链接可以跳转到对应的源码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/Eircb9J2TbS2y8SgWLzFBw/zh-cn_image_0000002838712183.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=A223F4F223B5A5BB1F71216B9233D811299D97E791B378E5EED86D7F5FE5A76F)

3. 支持查看指定地址的内存，填写内存地址，点击**View** 即可查看。也可以直接右键点击变量查看内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/x3S8G6S_Qmiuz-4Ms127Tw/zh-cn_image_0000002838712181.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=980AFB95F6537C07E9FC5B20B64B11D14C47127FED31C0C639EEF7963E56AED4)

   点击**Settings**，可设置进制、偏移量和展示的内存字节数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/MUNY2xveQ66fD3U_62GlDw/zh-cn_image_0000002838712187.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCAF22AAE130ED3CD4A680167E27127A87DEE26376F7DCEDA0F9924F073B4C57)

