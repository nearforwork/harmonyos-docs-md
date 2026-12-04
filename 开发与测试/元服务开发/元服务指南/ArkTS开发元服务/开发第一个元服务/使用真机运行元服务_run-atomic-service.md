# 使用真机运行元服务

1. 将真机与电脑连接。具体指导及要求，请参见[运行应用/服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-device)。

2. 选择**File** > **Project Structure...** > **Project** > **SigningConfigs** 界面，勾选"**Support HarmonyOS** "和"**Automatically generate signature** "，单击界面提示的"**Sign In** "，使用华为账号登录。等待自动签名完成后，单击"**OK**"即可。

   > 说明
   >
   > 在自动签名的过程中，会校验APP ID和包名的合法性。如出现报错，请及时修改。访客模式无法使用自动签名功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/yBJnlmShQUW4JmsaeRwhSQ/zh-cn_image_0000002714524592.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEE0BB60C88C0E813101C761F3E83DEBB8695BD1ACDA1AF4AAA62D6174A4AA5F "点击放大")
3. 在编辑窗口右上角的工具栏，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/PH0LgTLxSHW0pjI6rK588A/zh-cn_image_0000002743963531.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED06AAA07AD199BED6712384447DA0DC63C76E3ECBEDECBB0C848478C39E7DFC)按钮运行。效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/FBtj06yMSY6mSQe8eF3NnA/zh-cn_image_0000002714364632.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F8020EEBCE759AA11C7EE7E1F0918CF6F1461369C3EAC39E7660AA5FCD0AA8A "点击放大")
4. 将元服务的卡片添加到桌面，以便访问元服务。
   * 在桌面上双指捏合，进入桌面的编辑模式。
   * 点击底部的"服务卡片"。
   * 在卡片添加页面，选择要添加到桌面的卡片，点击"**添加到桌面**"，完成卡片添加。

   完成卡片添加后，可以在真机上测试元服务卡片的动效，也可点击卡片空白区域测试拉起元服务页面的功能。
5. 拉起元服务页面进行测试。 可以使用[Ability助手](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/aa-tool)拉起元服务页面。

   ```screen
   hdc shell aa start -a EntryAbility -b 元服务包名
   ```

恭喜您已经完成了第一个HarmonyOS元服务，快来探索更多的HarmonyOS功能吧。

