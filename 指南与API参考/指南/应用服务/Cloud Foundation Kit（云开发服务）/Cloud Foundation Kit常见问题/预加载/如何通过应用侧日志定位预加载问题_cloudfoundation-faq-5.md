# 如何通过应用侧日志定位预加载问题

预加载的日志进程为"clouddevelopproxy"，日志过滤选择"No filters"。

下文列举几种场景下的日志提示信息：

* 场景一：系统服务在应用安装期间预加载数据成功

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/zWSA820-Rl6375tcLSYVSw/zh-cn_image_0000002826632561.png?HW-CC-KV=V1&HW-CC-Date=20261130T072732Z&HW-CC-Expire=31536000000&HW-CC-Sign=70BBA819293DEAC555ABF2F98DA1606291FB8DC6916A7C5D7EBF2289F01B6FAC)

  预加载数据成功时日志会提示：http onSuccess code: 200，并且提示预加载的数据大小：get rsp data, len 47（单位为字节）。
* 场景二：应用调用getPrefetchResult接口获取预加载数据成功

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/1IfAZIdRReOzuTSNf22hMg/zh-cn_image_0000002826512621.png?HW-CC-KV=V1&HW-CC-Date=20261130T072732Z&HW-CC-Expire=31536000000&HW-CC-Sign=71DDC5E4AE75A60FB0A0F68E4AD7E99581C2DA8E3493721EA2A0C107539E16F2)

  数据获取成功时，无Error级别日志，会提示OnGetPreloadCache: end status:0。
* 场景三：应用调用getPrefetchResult接口获取预加载数据失败

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/SiAesVEASZ6iPeXwEyII-A/zh-cn_image_0000002798152626.png?HW-CC-KV=V1&HW-CC-Date=20261130T072732Z&HW-CC-Expire=31536000000&HW-CC-Sign=57A49482CB49D92D8FE8E8AA027DF5FC188702AA405D760D04FD4D7C7738FFCB)

  **问题现象**

  数据获取失败时，存在Error级别日志，会提示GetPreloadData get cache fail。

  **解决措施**

  出现此问题，可按照如下步骤排查和解决：
  1. 检查系统服务在应用安装期间预加载数据的日志。如果打印日志与上文场景一提示的日志信息不一致，则继续执行后续步骤。
  2. 确认是否存在多次调用安装预加载接口问题。安装预加载接口不支持多次调用。
  3. 排除以上原因后，检查日志中是否出现"appid **** is not in white list, to skip"或者"XXX Read timed out"。如果出现，请参考[运行应用时提示"appid **** is not in white list, to skip"](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-3)或者[运行应用时报"XXX Read timed out"异常](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-4)解决。

