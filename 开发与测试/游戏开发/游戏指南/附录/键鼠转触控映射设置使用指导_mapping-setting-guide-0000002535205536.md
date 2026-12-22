# 键鼠转触控映射设置使用指导

若HarmonyOS游戏支持输入转触控能力，玩家连接键鼠外设后可在游戏内自行设置键鼠触控映射关系，实现用键鼠操作畅玩手游。

## 打开设置界面

玩家连接键鼠外设进入游戏后，按"Ctrl+Shift+I"键即可打开设置界面，设置界面如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/N-BO0sm7QaWn94W-tboX5w/zh-cn_image_0000002566169017.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF0DEE9952147C4C9817B354B6C1784988AD0CD6AD4E5B38075229A258BBA54D)

## 触控映射

用鼠标将设置面板上的辅助按键拖放至游戏界面，点击已放置按键图标编辑映射键值及设置属性（点击叉号取消设置），即可实现触控映射。直接点击游戏界面空白区域可快捷放置"普通点击"按键。

辅助按键设置说明如下：

|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|辅助按键|按键简介|设置说明|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/dhmlAppjSumZ6mhViM-K5g/zh-cn_image_0000002566847045.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C7A62D565E346193FB0929882DF5CDBC1537FC4FEE96F2BDE1B198911BDF06A "点击放大") （一般按键）|将一般的外设按键转换为屏幕上对应坐标的触控事件。|点击屏幕空白区域可直接添加，也可拖动添加。添加后点击设置映射键值，可以设置单键也可以设置组合键。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/sO1I5MWiQB6UgpY4HovNcQ/zh-cn_image_0000002535762414.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AEC4B08608C5F60A0FF2230CCF8D680D71B22E9AE9DC75146319E4CB7D6A941 "点击放大")|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/l4gTXXqCS7mragEJECgJ0g/zh-cn_image_0000002567007411.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=859C20F517EE21B668F250E36FA3CB4C03031BC5539B98C7A396CC197346CF2B "点击放大") （按住按键+移动鼠标控制视角，观察四周情况）|长按该键位，以鼠标移动方位控制视角移动。|支持调整灵敏度。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/XQjPlaU4Tfqx4KxoHFJsYA/zh-cn_image_0000002535928348.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFE724D6B70D6E3E522A35B8CFA7B647C8C19BC7191FC4C802C7722315E7EE3C "点击放大") （鼠标右键拖动控制视角，观察四周情况）|长按鼠标右键，以鼠标移动方位控制视角移动。|支持调整灵敏度。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/IHe6IDUuQGKQgr9fEdrnFw/zh-cn_image_0000002536088406.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=74ADBE3D70261AE21C8051CE27EBF5DA19CDA32253F61BACE3A02E7D1F985463 "点击放大") （键盘按键控制视角，观察四周情况）|通过长按键盘控制视角移动，按键需设置在移动视角位置上。|支持调整灵敏度。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/1b6ol_PWTcSSbUEvmoFEbA/zh-cn_image_0000002535928606.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=093EE638C60FCD13C2F8C3A87215C24D5D6998E4A4296492BEAE0CCB5F8FD915 "点击放大") （键盘控制人物移动方向）|该按键可拖动至游戏内的移动轮盘上，用键盘控制人物移动方向。|支持单独为每个方向设置键，支持调整按键大小。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/3uEaxJwwTzy0I8ECdiv1Lw/zh-cn_image_0000002536088650.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C70E6BD5EC15F8AB98C03BBB64C5551F60696E7A24645C39608D3840430E3B1 "点击放大") （用于游戏的方向技能）|将对应的外设按键转换为屏幕上的坐标触控事件，可长按。|支持设置技能范围和拖动半径，通过设置以画面中心为圆点调整范围，与实际技能释放范围对应。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/HRXNExpFQIi0lNkLVUyJvA/zh-cn_image_0000002567008621.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=297767F4D6D8DED8E2656E24B0B3DF69DF5A26476A785F50A418F153AD56EEC4 "点击放大") （按下按键锁定/解锁鼠标）|3D游戏专用，可自定义键位，第一次按下键位后，隐藏鼠标，以鼠标移动方向控制视角转动，第二次按下键位显示鼠标，并不再有控制视角功能。|支持单独为上下与左右调整灵敏度。 > 说明 > 部分灵敏度的设置可能与游戏自身灵敏度设置冲突不生效，需要自行在游戏设置中调节。|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/XHAV52QaRnGoLt6M6cIcww/zh-cn_image_0000002566848777.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2FB67E1BA17E26B904B51A93368BC8127E66E0A61230F4FA1C6E1F51182402A "点击放大") （鼠标左键，启用准星键后生效）|鼠标左键转换为屏幕上的坐标触控事件，仅当设置准星键后，在游戏中按住准星键，进入准星状态才能使用。|-|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/SwQFL-WtRoW7NR6rvfM43g/zh-cn_image_0000002566848913.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D2813376F9B445A4064F0DEDF45FEED5A91F3F7AFDED2A6AF9C054C1A7C03AA "点击放大") （右键点击控制移动位置）|该按键可拖动至游戏内的移动轮盘上，适用于俯视角游戏。|支持调整按键大小，支持调整移动惯性。|

