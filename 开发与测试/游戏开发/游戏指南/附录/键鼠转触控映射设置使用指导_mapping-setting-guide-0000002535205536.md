# 键鼠转触控映射设置使用指导

若HarmonyOS游戏支持输入转触控能力，玩家连接键鼠外设后可在游戏内自行设置键鼠触控映射关系，实现用键鼠操作畅玩手游。

## 打开设置界面

玩家连接键鼠外设进入游戏后，按"Ctrl+Shift+I"键即可打开设置界面，设置界面如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/N-BO0sm7QaWn94W-tboX5w/zh-cn_image_0000002566169017.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9173BB34B282FFE59DA3F8A58FE72CBF134BAA6B3335264BEE58178CE55C08AF)

## 触控映射

用鼠标将设置面板上的辅助按键拖放至游戏界面，点击已放置按键图标编辑映射键值及设置属性（点击叉号取消设置），即可实现触控映射。直接点击游戏界面空白区域可快捷放置"普通点击"按键。

辅助按键设置说明如下：

|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|辅助按键|按键简介|设置说明|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/dhmlAppjSumZ6mhViM-K5g/zh-cn_image_0000002566847045.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC2FB981E9C9EA53701544EF3561931059C770F996E565F948F8A55A868DF8CC "点击放大") （一般按键）|将一般的外设按键转换为屏幕上对应坐标的触控事件。|点击屏幕空白区域可直接添加，也可拖动添加。添加后点击设置映射键值，可以设置单键也可以设置组合键。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/sO1I5MWiQB6UgpY4HovNcQ/zh-cn_image_0000002535762414.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=66ABFB95CF3724C4DD789DAA5AEA33A3030F9408501AAA7C730434AEE38776D1 "点击放大")|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/l4gTXXqCS7mragEJECgJ0g/zh-cn_image_0000002567007411.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8931E1D35F901684956545CDFEFEF79CC1ECAC86F08B6C217ED0D8FFFB45B4D7 "点击放大") （按住按键+移动鼠标控制视角，观察四周情况）|长按该键位，以鼠标移动方位控制视角移动。|支持调整灵敏度。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/XQjPlaU4Tfqx4KxoHFJsYA/zh-cn_image_0000002535928348.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=363D998115FB100EE801A9165E5BF5311161A99733B6DF578F905DB57E729E55 "点击放大") （鼠标右键拖动控制视角，观察四周情况）|长按鼠标右键，以鼠标移动方位控制视角移动。|支持调整灵敏度。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/IHe6IDUuQGKQgr9fEdrnFw/zh-cn_image_0000002536088406.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F07E1D6BD477F7A082AE6FADF682210B9EC24DD1C78B231A8565984273A6B61 "点击放大") （键盘按键控制视角，观察四周情况）|通过长按键盘控制视角移动，按键需设置在移动视角位置上。|支持调整灵敏度。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/1b6ol_PWTcSSbUEvmoFEbA/zh-cn_image_0000002535928606.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=50FD6402B2B5C79615DC1565556F8D8BA08BB3CDD8A02F118814DC2B52A1B9F2 "点击放大") （键盘控制人物移动方向）|该按键可拖动至游戏内的移动轮盘上，用键盘控制人物移动方向。|支持单独为每个方向设置键，支持调整按键大小。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/3uEaxJwwTzy0I8ECdiv1Lw/zh-cn_image_0000002536088650.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FA5CBBE57F5093DADAEC83292E23956C91B0778E19FBDBF4C2DBE03828ED7D7 "点击放大") （用于游戏的方向技能）|将对应的外设按键转换为屏幕上的坐标触控事件，可长按。|支持设置技能范围和拖动半径，通过设置以画面中心为圆点调整范围，与实际技能释放范围对应。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/HRXNExpFQIi0lNkLVUyJvA/zh-cn_image_0000002567008621.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E25CF4AC0221F9FBB0B7A26F293AF5580E965E611C0443E3D74F52E0B81D5C3B "点击放大") （按下按键锁定/解锁鼠标）|3D游戏专用，可自定义键位，第一次按下键位后，隐藏鼠标，以鼠标移动方向控制视角转动，第二次按下键位显示鼠标，并不再有控制视角功能。|支持单独为上下与左右调整灵敏度。 > 说明 > 部分灵敏度的设置可能与游戏自身灵敏度设置冲突不生效，需要自行在游戏设置中调节。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/XHAV52QaRnGoLt6M6cIcww/zh-cn_image_0000002566848777.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC1AD336C28484C2636D6ED7C9E6640AC6156D8ECDC8375F9070FB60E2A11ACE "点击放大") （鼠标左键，启用准星键后生效）|鼠标左键转换为屏幕上的坐标触控事件，仅当设置准星键后，在游戏中按住准星键，进入准星状态才能使用。|-|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/SwQFL-WtRoW7NR6rvfM43g/zh-cn_image_0000002566848913.png?HW-CC-KV=V1&HW-CC-Date=20261214T084230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE38EFE319CBA49C10A559E434DEE3A7999940485731E790A52ACB3B45803069 "点击放大") （右键点击控制移动位置）|该按键可拖动至游戏内的移动轮盘上，适用于俯视角游戏。|支持调整按键大小，支持调整移动惯性。|

