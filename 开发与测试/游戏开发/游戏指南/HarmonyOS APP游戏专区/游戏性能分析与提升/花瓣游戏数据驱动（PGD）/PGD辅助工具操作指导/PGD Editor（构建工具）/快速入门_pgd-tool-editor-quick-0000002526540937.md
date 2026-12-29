# 快速入门

通过如下示例简单演示PGD Editor的使用。

## 第一步：创建一个空项目

参考[官方文档](https://docs.unity.cn/cn/2021.3/Manual/UnityManual.html)创建一个空项目。

## 第二步：添加PGD World

在场景中新建一个空GameObject，并添加PGD World组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/9g9OtgB8Qhi4lKlyFVjk4A/zh-cn_image_0000002526542327.gif?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC88A5B58B229AA49731FB65C702534301FE75F50B431FB605CCFB4A91F55F20 "点击放大")

## 第三步：添加PGD Entity

1. 在已创建的GameObject下添加一个Cube。
2. 在Cube上挂载PGD Entity组件，并添加PgdPosition，PgdScale，RotationEuler三个预置Component。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/u0bo89tmQeeZB8hM65SonA/zh-cn_image_0000002529217585.gif?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=90B18A9B593C1BDFE0317743BF2D0816C6D638F06468605ECA6F11A57E7591A0 "点击放大")

## 第四步：添加PGD Systems

1. 添加一个和GameObject存在交互的System。示例如下：

   ```screen
   using Pgd;
   using Pgd.UnityExtension.Runtime;
   namespace script
   {
       public class CustomSystem : PgdSystem<PgdPosition, PgdScale, RotationEuler>
       {
           public System.Numerics.Vector3 MoveSpeed;
           public System.Numerics.Vector3 ScaleSpeed;
           public float RotationSpeed;
           private int_direction = 1;
           protected override void OnUpdate()
           {
               var delta = Tick.DeltaTime * _direction ;
               _direction *= -1;
               foreach (var (positions, scale, rotation, entities) in GetQuery().ArchetypeChunk) {
                   for (int n = 0; n < entities.Length; n++) {
                       // 位置更新
                       positions[n].vec3 += delta * MoveSpeed;
                       // 缩放更新
                       scale[n].vec3 += delta * ScaleSpeed;
                       // 旋转更新
                       var rotationDelta = delta * RotationSpeed;
                       rotation[n].x += delta * rotationDelta ;
                       rotation[n].y += delta * rotationDelta ;
                       rotation[n].z += delta * rotationDelta ;
                   }
               }
           }
       }
   }
   ```

   将上述脚本保存在Assets文件中。示例如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/o-KH-YzeTse0JwBsfd9xeA/zh-cn_image_0000002497538036.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=82AA66E6F868BFA9C828E1DCC677DAEA6C86B2FEA6A85361D2BAEE62CE98F42C)
2. 在GameObject中挂载PGD Systems组件。 在该组件的World标签页挂载先前创建的World组件，在该组件的Systems标签页添加上述自定义的System（该System会被自动识别）。具体操作请参见[PGD Systems组件](https://developer.huawei.com/consumer/cn/doc/games-guides/pgd-tool-editor-systems-0000002494261300)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/-gCpjaQ4TEmlnXZDO0KrXQ/zh-cn_image_0000002529098245.gif?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=220A861CA4C849834FED39D0121181F1EEBEB6B48E563E9EFB53AD8275D961DC "点击放大")
3. 在Systems组件中，调整System变量值，完成后注意保存（Ctrl+S）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/IgL0QSVuRkmRFSGqRYaRtA/zh-cn_image_0000002497538316.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=A424FA6405BE50776CD6ED58994A778BB39BAE501F02367C88C84333638FABD7)

## 第五步：运行

进入Play Mode，若看到Cube的位置和大小及旋转角度在发生变化，说明该示例正在正常运行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/QyYs9ofFTGSBy6qfFyg6tQ/zh-cn_image_0000002497378450.gif?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A3B3B3710E2FFD0F1134E1438CC00E28872ECF2C0E022F5200726E902153962 "点击放大")

