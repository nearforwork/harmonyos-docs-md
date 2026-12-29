# 录屏

在应用开发过程中，可以使用录屏功能录制应用的运行状态，并通过录屏文件向他人展示正在开发的应用的各种功能效果。

## 使用约束

* 如果设置了锁屏密码，录屏开始前请解锁设备屏幕，并且录屏时需要保持设备的屏幕解锁状态，锁屏会导致录屏应用无法正常拉起或退出。
* 穿戴设备、模拟器不支持录屏。

## 通过DevEco Studio录屏

1. 连接真机设备，并在其中运行应用。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/bl3nYD8HRPuPXiSr6qxtCg/zh-cn_image_0000002821743803.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C36F92ED052E9088E49A1B44E3D8299F91BABBED184677348EC15A5FF841DCFA "单击放大")，即可开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/WOAMCmgZRSS5N3BCQQ7QgQ/zh-cn_image_0000002793023860.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EC3E031BDB9C9B2A92AD7D3CA83A0A7EEEA984BACA6AD7FA1D1EF4374E1B13B)

4. 录屏时，需要先选择录屏文件的保存路径，开发者可使用默认路径或[设置自定义路径](#section89111791511)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/j3gFdxGoTU-xNvfW9ceQCA/zh-cn_image_0000002821823811.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B9C9C41225920B89334449F66D0529455E0677C79E337FB5B68D2CBD12D2EB6)

5. 路径选择完毕后，点击**Start Recording**开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/BNxoDLhQSha6d0JfXz9-vQ/zh-cn_image_0000002821823813.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F57E5A78D71F8C878206C3DA7744BA8839CAB2F164344B8C7696E94C87E9AFED "单击放大")

6. 录制完操作流程之后，点击**Stop Recording**结束录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/0mBIXqV9Ruaz_BSyoU3n_g/zh-cn_image_0000002821743807.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=94477794A2612DB8570071FD115EAECB41F2D58B1F930A74ACBFE938955BB643 "单击放大")

7. 结束录屏后，录屏文件将会保存到之前选择的路径下，可以选择调用系统播放器播放视频文件或打开文件所在的文件夹。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/t82pbPW-SgufrVKEzeVDDQ/zh-cn_image_0000002792863900.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2594A56EB7395484DF170E6FE165D46F2CCC639A2B9D8F746CDD8C1D4F8A031 "单击放大")

## 设置录屏自定义路径

1. 点击DevEco Studio底部**Log** 页签，选择**HiLog >** **Settings** **>** **Record Screen**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/6spH64lTQqKYEcANJ5Ctbw/zh-cn_image_0000002793023866.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9BB8AB6FA73E9C85793F04B02EA41D90DE993290CE44545CC58C41323F7A08F)

2. 在弹出的界面选择自定义路径，当设置好路径并勾选"Use the selected path and auto-generated file name as defaults and don't ask again"选项后，录屏时将自动使用此时设置的路径以及以录屏时的时间戳构造的文件名作为录屏文件的保存地址及文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/xdnfehijTbqn9FzzkBIRwQ/zh-cn_image_0000002821823817.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1797C5470CAB67E039B36F00CAD22DF3E12DCD856005CE55F0DB0F29BCE482B)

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

   * 如果查询的结果中包含uri字段，则返回值第三行对应的录屏文件路径不允许直接下载。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/nMcTBb7dQgiUYq1xN9xfPg/zh-cn_image_0000002821823819.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=066791299BEC256706EB0EFA099C8D4F5344A2F26891A4009B64682E751A8CF2)

     需要再执行如下命令，指定该uri，将录屏文件复制到有下载权限的路径中（如/data/local/tmp）。

     ```bash
     hdc shell mediatool recv "file://media/Photo/2/VID_1736853237_001/test.mp4" /data/local/tmp
     ```

     命令返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/JqPjJa6pQrmvPl2EL5pnqQ/zh-cn_image_0000002792863906.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=57FDBA4167AD5C0881E0B90ED3AE76A4F6227411326B01493B95273A613830DB)


   * 如果查询结果不包含uri字段，则返回值第二行即为录屏文件路径{RecordFile}。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/NVCNHcqQRcSzai605k3CLQ/zh-cn_image_0000002793023864.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBF7817FAF69C772D5A388039D5E233A099870D0BFDD023EC1DD95EC2E7B3A89)

4. 指定上一个步骤中获取到的录屏文件路径{RecordFile}，下载录屏文件到本地。

   ```bash
   hdc file recv {RecordFile} d:\test.mp4
   ```

