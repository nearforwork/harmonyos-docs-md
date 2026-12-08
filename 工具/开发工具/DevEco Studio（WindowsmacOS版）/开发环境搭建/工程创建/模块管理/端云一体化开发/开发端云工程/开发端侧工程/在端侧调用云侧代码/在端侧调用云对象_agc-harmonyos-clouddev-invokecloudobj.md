# 在端侧调用云对象

云对象开发完成后，您可以为其生成端侧调用接口类，供后续端侧工程调用云对象使用。

## 前提条件

请确保[云对象已正确开发并部署](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploycloudobj)。

## 操作步骤

1. 右击云对象（以"my-cloud-object"为例），选择"Generate Invoke Interface"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/OFQEif6TRrC8iENhv8pdPQ/zh-cn_image_0000002179498324.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=C202EFFFB0D3C177F2EB296C6200FBE68E4AF2489C724F3118C55DD01D9E343E)

2. 在弹出的"Generate Invoke Interface"窗口，可以看到生成的端侧调用接口类将默认存储在"Application/cloud_objects"模块目录下，点击"OK"确认。您也可以点击"..."按钮自定义存储目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/5FwNBZhOQB6QktbgD7cYYg/zh-cn_image_0000002214704581.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B247EE693CF3A054365C402DE1DF92146A2BDA1452C5BD6130087C17E46C1F8)

3. DevEco Studio自动打开指定的端侧调用接口类存储目录，该目录包含"ImportObject.ts"文件和"my-cloud-object"文件夹。
   * "ImportObject.ts"文件：定义了importObject方法，可以通过该方法来实例化一个云对象的代理。
   * "my-cloud-object"文件夹：包含了该云对象在端侧可能用到的所有模型。示例中只有一个"MyCloudObject.ts"文件，如果有其它的模型也将生成在该文件夹下。
   * "MyCloudObject.ts"文件：定义了MyCloudObject class，并且定义了add和subtract两个方法。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/oUANce-mRUeFS2CsqXp2Sg/zh-cn_image_0000002214704573.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD7AD9E83249A74C4FBB78318186ED45D882616157CC5F0CAE80CC6C8577C492)
4. 在代码文件中引入云对象。

   ```screen
   import { MyCloudObject, importObject } from 'cloud_objects';
   ```

5. 调用云对象中的方法。

   ```screen
   let myCloudObject = importObject(MyCloudObject); // 使用importObject实例化MyCloudObject的代理
   myCloudObject.add(1, 2).then(addResult => {
     console.log(`1 + 2 = ${addResult.result}`);
   }); // 忽略异常处理
   myCloudObject.subtract(6, 3).then(subtractResult => {
     console.log(`6 - 3 = ${subtractResult.result}`);
   });
   ```

   由于"Generate Invoke Interface"时已经生成所需要的模型以及importObject方法，因此在编码时可以很方便地使用联想、自动引入等DevEco Studio提供的高阶能力，如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/ceCM1onaQ1OkjiwdYR2zPg/zh-cn_image_0000002179498328.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF478E85665791638466930AE7D680226693433D79E8FDA9DD74D1CEA15438D)

