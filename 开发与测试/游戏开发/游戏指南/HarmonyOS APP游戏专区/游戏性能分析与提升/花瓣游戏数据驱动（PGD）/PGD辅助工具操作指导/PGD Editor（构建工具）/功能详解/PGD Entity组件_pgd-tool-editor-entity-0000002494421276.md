# PGD Entity组件

PGD Entity为实体操作模块，开发者可以通过可视化方式操作实体。

## 界面布局

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/VqzVqRcgQKGg7WVvJBm5jQ/zh-cn_image_0000002529468791.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=18D2B84139EE72344DD100C18B1924E63918BF415EAF60617132C3D99D48A7A3)

|界面|说明|
|:--------------------|:-----------------------------------------------------------------------------------------------------------|
|EntityId|显示为Entity的Id。|
|Filter|提供Tag和Component的筛选功能。 使用空格分隔多个筛选条件，多个筛选条件按照"或"逻辑筛选。|
|Tags[x]|显示Entity中已添加的Tag，中括号中的数字表示当前Entity已添加的Tag数量。 例如：Tags[1]表示已添加1个Tag。 鼠标右键点击对应Tag，支持删除和跳转至Tag源码（需项目中存在对应Tag源码）。|
|Tags[x]右侧的"+"按钮|该按钮表示新增一个Tag。 点击后弹出一个Tag列表弹窗。|
|Components[x]|显示Entity中已添加的Component，中括号中的数字表示当前Entity已添加的Component数量。 例如：Components[3]表示已添加了3个Component。|
|Components[x]右侧的"+"按钮|该按钮表示新增一个Component。 点击后弹出一个Component列表弹窗。|
|Component右侧的"-"按钮|该按钮表示删除一个Component。|
|Component右侧的"→"按钮|点击后跳转至Component源码（需项目中存在对应Component的源码）。|

## 创建PGD Entity组件

> 说明
>
> 使用PGD Entity前，请先创建PGD World，且PGD Entity需在PGD World节点的子节点中。

1. 在场景中新建GameObject，或选中已创建好的GameObject，进入Inspector。
2. 选择"Add Component > PGD > PGD Entity"，添加PGD Entity组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/k0Og0q2BT9ubm6H-X0MaJA/zh-cn_image_0000002529098933.gif?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DB5859DB972C072C4CC463EF3014881392AB373BC49900D0AEE8B17F5C17A15 "点击放大")

## 管理Tag

### 添加/删除预定义Tag

1. 点击Tags[x]右侧的"+"按钮，新增一个PGD预定义的Tag。 Inactive表示Entity是否激活，与GameObject的激活状态绑定。

2. 点击鼠标右键，选中已添加的Tag，您可以删除或跳转至Tag源码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/EAgI_MNuTLudAo77xZe-0g/zh-cn_image_0000002529219017.gif?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F80E605C5FAD6E8CEADAF4BFA70BE60362B76EE5E302EEEB3ADA9E643C33C59D "点击放大")

### 添加自定义Tag

除此之外，还提供了自定义Tag。

1. 自行实现ITag的接口定义。示例如下：

   ```screen
   // CustomTag.cs
   // 定义一个CustomTag
   public struct CustomTag: ITag { }
   ```

2. 完成定义之后，点击Tags[x]右侧的"+"按钮，新增已定义好的Tag。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/IanDMZP9S4GCTbt0iVeikA/zh-cn_image_0000002497539062.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE778A4FD13F9BEA151E6B000C83FC09437BD1FB8C9DBCA8E794D7D79925E9B3)

## 管理Component

> 说明
>
> 创建PGD Entity时，会在Component中新增一个名为GoEcsLink的默认Component，用于表示当前Entity与GameObject的绑定关系，这个Component不可修改。

### 添加/删除预定义Component

1. 点击Components[x]右侧的"+"按钮，新增一个PGD预定义的Component。
2. 对每个Component中对应变量进行赋值。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/njx4BM-UQ7iwpewZF5aSJA/zh-cn_image_0000002529219133.gif?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=821304C64105A9434D024430D5F8F7B30ABCD15BE9A99D702FB3B9BEBCF518E5 "点击放大")

   |指标|说明|
   |:------------|:-----------------------------------------------------------------------------|
   |Name|Entity名称。|
   |PgdPosition|Entity位置。 在编辑模式下该Component已与GameObject的Position进行绑定。|
   |PgdRotation|Entity的旋转。 四元数的形式表示，在编辑模式下该Component已与GameObject的Rotation进行绑定，并自动将其转换为欧拉角形式表示。|
   |RotationEuler|Entity的旋转。 欧拉角形式表示，在编辑模式下该Component已与GameObject的Rotation进行绑定。|
   |PgdScale|Entity的缩放大小。 在编辑模式下该Component已与GameObject的Scale进行绑定。|
   |PgdTransform|4*4的float矩阵。|

3. 点击Component右侧的"-"按钮，删除一个Component。点击Component右侧的"→"按钮，跳转至Component源码，且仅能跳转Component脚本源码在项目中的Component。

### 添加/删除自定义Component

除此之外，还提供了自定义Component。

1. 自行实现IComponent接口。示例如下：

   ```screen
   // CustomComponent.cs
   // 定义一个CustomComponent
   public struct CustomComponent:IComponent
   {
       public string Name;
       public float HealthPoint;
       public double Attack;
       public int Defence;
   }
   ```

2. 点击Components[x]右侧的"+"按钮，选择新增的自定义Component。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Alfu66FXQquzAh9Y15l56Q/zh-cn_image_0000002497539192.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D3EAC3A6F0656DCEC00D8D468FC6E6A00C4C57C24ACA6B9C6E513FCEB1C54B6)

3. 选中新增之后，会展示具体字段，可以给其赋值。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/r_FlUb8_TyqjQskOZ-LqTw/zh-cn_image_0000002529099215.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=365F4746ED1D464F8B043D58F91366EFB8498BE8C8EA772EAAAEDC9B65A43DE1)

## 查看运行数据

通过Inspector展示当前运行数据。

运行时，Inspector会额外展示Match Systems，用于展示处理当前Entity的System集合，开发者可以通过System禁用功能和System提供的变量控制运行时行为。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/i3cMiArTRSWTMH2c-OVqTA/zh-cn_image_0000002529219277.gif?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F032F04586E37ADE4E4D7F61CFEE2F14B54DF76243743EFC0DCABCE0D9B83C79 "点击放大")

