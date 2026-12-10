# 录屏

在应用开发过程中，可以使用录屏功能录制应用的运行状态，并通过录屏文件向他人展示正在开发的应用的各种功能效果。

## 使用约束

* 如果设置了锁屏密码，录屏开始前请解锁设备屏幕，并且录屏时需要保持设备的屏幕解锁状态，锁屏会导致录屏应用无法正常拉起或退出。
* 穿戴设备、模拟器不支持录屏。

## 通过DevEco Studio录屏

1. 连接真机设备，并在其中运行应用。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/h1CxdciHTa-4memCMkEvdQ/zh-cn_image_0000002821743803.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=53F39D36A2A66DF98F72F717F43CBABDC8313D32B5451B63CAFDFBC0A4EE861A "单击放大")，即可开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/FKt2B8JUSnKoP0O51ZAtXw/zh-cn_image_0000002793023860.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6B239D16DF4FA81398B5D999A0B575881A65FC21383DF90C433A636C6AAFA6C)

4. 录屏时，需要先选择录屏文件的保存路径，开发者可使用默认路径或[设置自定义路径](#section89111791511)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/1td-yK8QSlW1VET8sdrlxw/zh-cn_image_0000002821823811.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=F918F3F0D319A7820113D3B9D99EE5C62D153F837A6DC1E5634632AA6446521B)

5. 路径选择完毕后，点击**Start Recording**开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/DgkrCv-TR1SS9e17ZMS1Dg/zh-cn_image_0000002821823813.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=C548F1E358A7405E8CBC03EFA8C6B4EC1998C213223C4F68D947C11B80B84F8B "单击放大")

6. 录制完操作流程之后，点击**Stop Recording**结束录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/BaS-lXZEQciRNPSpIFspAA/zh-cn_image_0000002821743807.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC5A1F56F64ECC7EB08DD7635DFC6257B46FB996971BB515E358CFF8F3C26372 "单击放大")

7. 结束录屏后，录屏文件将会保存到之前选择的路径下，可以选择调用系统播放器播放视频文件或打开文件所在的文件夹。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/0fgm3U9fRuGOdbdlepTtsA/zh-cn_image_0000002792863900.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=37823BB376F5174310EA0B52D19C3CF8FA5F85A0B390992510AED9DF6D790DBF "单击放大")

## 设置录屏自定义路径

1. 点击DevEco Studio底部**Log** 页签，选择**HiLog >** **Settings** **>** **Record Screen**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/MzAbzc6dQv-ayqJvls_oCQ/zh-cn_image_0000002793023866.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=106320CF2665D20F851F69D7B10A79BC083FAEC9E2350E90A4D88485C2146CB2)

2. 在弹出的界面选择自定义路径，当设置好路径并勾选"Use the selected path and auto-generated file name as defaults and don't ask again"选项后，录屏时将自动使用此时设置的路径以及以录屏时的时间戳构造的文件名作为录屏文件的保存地址及文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/ZTumk_wmTqKmw8w9FuDk8Q/zh-cn_image_0000002821823817.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD9181E0810D7537D4ADBFB967F4547BBE756F621D5C9D16BDA2DA810C103CF2)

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

   * 如果查询的结果中包含uri字段，则返回值第三行对应的录屏文件路径不允许直接下载。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/0Rn-D3YLQsybzeoK82T4SA/zh-cn_image_0000002821823819.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DAEAC8B6DAC6369502FDE0E20C9314418281F7E2786192DDCC5CE8C05CD2160)

     需要再执行如下命令，指定该uri，将录屏文件复制到有下载权限的路径中（如/data/local/tmp）。

     ```bash
     hdc shell mediatool recv "file://media/Photo/2/VID_1736853237_001/test.mp4" /data/local/tmp
     ```

     命令返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/3YO2rDpDTEGU328qychYOA/zh-cn_image_0000002792863906.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=25D7177A0A0D8B1F0FAF9CA66A6FB082D30BE3AC6CE2EEF0DBB2B074A869B4C9)


   * 如果查询结果不包含uri字段，则返回值第二行即为录屏文件路径{RecordFile}。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/WTfGAQ1aQKaZ7NH1r1m8Hw/zh-cn_image_0000002793023864.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F7D0CD71D974A50FF2B097044D714D5D8C5C50BDE3DCBF7EC8DEF4318612C75)

4. 指定上一个步骤中获取到的录屏文件路径{RecordFile}，下载录屏文件到本地。

   ```bash
   hdc file recv {RecordFile} d:\test.mp4
   ```

