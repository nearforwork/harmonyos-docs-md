# 录屏

在应用开发过程中，可以使用录屏功能录制应用的运行状态，并通过录屏文件向他人展示正在开发的应用的各种功能效果。

## 使用约束

* 如果设置了锁屏密码，录屏开始前请解锁设备屏幕，并且录屏时需要保持设备的屏幕解锁状态，锁屏会导致录屏应用无法正常拉起或退出。
* 穿戴设备、模拟器不支持录屏。

## 通过DevEco Studio录屏

1. 连接真机设备，并在其中运行应用。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/mSslq31aTNy7P83XrvljAA/zh-cn_image_0000002821743803.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=888DE90A0E3883EE92E546569EFB8873233BBFA0E494F243A843C48BFAE03ACF "单击放大")，即可开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/d4RqPww8TEq31a7Qh6PWbA/zh-cn_image_0000002793023860.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B76A83B01EFD4119E21E68F34DF1AE3124757626BFF927C6C05E8A959FE5D29)

4. 录屏时，需要先选择录屏文件的保存路径，开发者可使用默认路径或[设置自定义路径](#section89111791511)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/TZK8dKILRPWhuRCavrTrKw/zh-cn_image_0000002821823811.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=21F8E0229BE5AFD89F25231FE80A16C63922358B0D1772FA4F1698FE6D6F9A99)

5. 路径选择完毕后，点击**Start Recording**开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/XRtaUs3mQ521caTQfj24Xg/zh-cn_image_0000002821823813.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=B810745760105A3147488F4A8225CF28078213BE6F768342291A7AD44C435D5D "单击放大")

6. 录制完操作流程之后，点击**Stop Recording**结束录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/Hn_6WQhMRzyJz5NtCgaw3g/zh-cn_image_0000002821743807.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F4E8791753B896D7DF68DA5B2AEDC0715E5B24DBBFC8652740A76F59693573A "单击放大")

7. 结束录屏后，录屏文件将会保存到之前选择的路径下，可以选择调用系统播放器播放视频文件或打开文件所在的文件夹。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/r3hjT1VpQFSDBwD0BZs9wg/zh-cn_image_0000002792863900.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BA75E4895DE153829BADAF5C7423F54CA60371D517C9DE2919FA9DD4EDE17BA "单击放大")

## 设置录屏自定义路径

1. 点击DevEco Studio底部**Log** 页签，选择**HiLog >** **Settings** **>** **Record Screen**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/jE69PRaMRQq74QZz8ehtvw/zh-cn_image_0000002793023866.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=911501CBB5FE56165BC9F1AA2BFA6F09E371AAB80002B16239BDC977B5A284DB)

2. 在弹出的界面选择自定义路径，当设置好路径并勾选"Use the selected path and auto-generated file name as defaults and don't ask again"选项后，录屏时将自动使用此时设置的路径以及以录屏时的时间戳构造的文件名作为录屏文件的保存地址及文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/XfodYQMETUKeXUEDXQVmPQ/zh-cn_image_0000002821823817.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6FC9099CB68929F1B903611DF3A8AF4260707661BE6C0238280E97B7AD6735C)

## 通过命令行方式录屏

hdc是可以用于调试的命令行工具，通过该工具可以实现录屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

1. 启动录屏。

   ```bash
   hdc shell aa start -b com.huawei.hmos.screenrecorder -a com.huawei.hmos.screenrecorder.ServiceExtAbility --ps "CustomizedFileName" "test.mp4"   // 指定录屏文件名称为test.mp4
   ```

2. 停止录屏。

   ```bash
   hdc shell aa start -b com.huawei.hmos.screenrecorder -a com.huawei.hmos.screenrecorder.ServiceExtAbility
   ```

3. 获取录屏文件位置，记录为{RecordFile}。

   ```bash
   hdc shell mediatool query test.mp4 -u
   ```

   * 如果查询的结果中包含uri字段，则返回值第三行对应的录屏文件路径不允许直接下载。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/6M-1kLf5S2-CPhoSrtvLUQ/zh-cn_image_0000002821823819.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3F441809F92E469675FC3E835BF4AF988201523C605F316B4FC4B43E8025366)

     需要再执行如下命令，指定该uri，将录屏文件复制到有下载权限的路径中（如/data/local/tmp）。

     ```bash
     hdc shell mediatool recv "file://media/Photo/2/VID_1736853237_001/test.mp4" /data/local/tmp
     ```

     命令返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/YUYSKk-RR3OuP-H-TwNbOA/zh-cn_image_0000002792863906.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BC1625C6EBC5BB71101A18D4FFED7091022AAED98C5F48CBDC8C5970D6D0966)


   * 如果查询结果不包含uri字段，则返回值第二行即为录屏文件路径{RecordFile}。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/KGB_t6AsTbapgIlmvjXzgQ/zh-cn_image_0000002793023864.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3464100D0E468A7D181FA89CFF3F64032C370318430D2F4FCE1E66DC4EBB1848)

4. 指定上一个步骤中获取到的录屏文件路径{RecordFile}，下载录屏文件到本地。

   ```bash
   hdc file recv {RecordFile} d:\test.mp4
   ```

