# 解析应用minidump/coredump文件

从26.0.0版本开始，DevEco Studio支持对应用minidump/coredump文件进行解析，展示堆栈信息，帮助开发者快速定位问题。

## 获取dump文件

* minidump文件：获取方式请参考[OH_HiAppEvent_SetEventConfig接口说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiappevent-watcher-crash-events#oh_hiappevent_seteventconfig接口说明)。
* coredump文件
  1. 应用需要在module.json5中配置[ohos.permission.ALLOW_COREDUMP权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionallow_coredump)，配置方式请参考[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)。
  2. 在2in1设备的任务管理器中右键应用进程，选择**创建转储文件** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/tRiDlLMzS3eYYWyPdiyI9Q/zh-cn_image_0000002793023912.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=0684F9C16B56980C2AFF8D7B8792E01F3AD5ACDD55F1436303FE55DCD0AA9261)

  3. 创建成功后，会提示coredump文件的保存位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/hW7dDC2SSC-FjusWo2FrvQ/zh-cn_image_0000002793023910.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=62C671CFF88C38EE7566D6115A5566555CFC41C8F5209B8FAD72C2B167532C52)

## 解析dump文件

1. 打开DevEco Studio的**Log** 窗口，点击**AnalyzeDump** 页签打开界面，选择要解析的dump文件和带调试信息的so目录（默认是模块下的build/{product}/intermediates/libs/{target}/{abi}，其中product和target默认是default，{abi}是设备CPU架构类型，如arm64-v8a），点击**Start Analyze** 开始解析。 说明
   >
   > 应用产生的dump，需要借助同一次构建生成的so文件中的符号信息才能解析。若使用源码变更后重新构建生成的so目录，可能会因符号不一致导致解析结果不准确或解析失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/_ll6eGdkQLqcbD5Je6rP3A/zh-cn_image_0000002821823857.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0AA7583BB43355D03D3471553B47ECE81FB99ABBC2F5377DEC2F72CA15A8E76)
2. 等待解析成功后，默认会展示异常线程和对应的堆栈，展开堆栈可查看变量信息，支持切换查看不同线程的堆栈，点击堆栈中的超链接可以跳转到对应的源码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/74ovKb62TOuzMl_XumR-TQ/zh-cn_image_0000002821823863.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC2E423D09D3BA2AFCC38E15403305488EB68D1007A8F51464F36D64C330F884)

3. 支持查看指定地址的内存，填写内存地址，点击**View** 即可查看。也可以直接右键点击变量查看内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/2IXYiaaqQ8SNAiEaZeQXBQ/zh-cn_image_0000002821823859.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A9306E550C5C93261C95A6FF7875D13A3A30DBAACE7452F629EAC74F940365F)

   点击**Settings**，可设置进制、偏移量和展示的内存字节数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/FOZAgzUvSIiyO1H9EIu7dQ/zh-cn_image_0000002793023914.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=79279BF6947BA5E3EECCE1BD7BC2E624DF9EF1067E0844A90555F37E6D6C2EC1)

