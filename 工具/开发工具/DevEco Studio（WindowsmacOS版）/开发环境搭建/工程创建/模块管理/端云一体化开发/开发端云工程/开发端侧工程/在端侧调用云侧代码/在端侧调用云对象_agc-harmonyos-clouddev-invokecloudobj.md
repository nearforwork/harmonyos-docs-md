# 在端侧调用云对象

云对象开发完成后，您可以为其生成端侧调用接口类，供后续端侧工程调用云对象使用。

## 前提条件

请确保[云对象已正确开发并部署](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-deploycloudobj)。

## 操作步骤

1. 右击云对象（以"my-cloud-object"为例），选择"Generate Invoke Interface"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/kiq67lkgQL6TFQM1qVRgoA/zh-cn_image_0000002179498324.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C5F1247FAA3136CC4FB9F0BDB0DECA1DC05BA708066FC4F9B075E4A4525178)

2. 在弹出的"Generate Invoke Interface"窗口，可以看到生成的端侧调用接口类将默认存储在"Application/cloud_objects"模块目录下，点击"OK"确认。您也可以点击"..."按钮自定义存储目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/nmvdCBB_Rp6KmyuMXI_KQA/zh-cn_image_0000002214704581.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5B1E3EFB8D82D07167207F06D1E12BF75A48A850156CCC705D978B1EDD0935C)

3. DevEco Studio自动打开指定的端侧调用接口类存储目录，该目录包含"ImportObject.ts"文件和"my-cloud-object"文件夹。
   * "ImportObject.ts"文件：定义了importObject方法，可以通过该方法来实例化一个云对象的代理。
   * "my-cloud-object"文件夹：包含了该云对象在端侧可能用到的所有模型。示例中只有一个"MyCloudObject.ts"文件，如果有其它的模型也将生成在该文件夹下。
   * "MyCloudObject.ts"文件：定义了MyCloudObject class，并且定义了add和subtract两个方法。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/ygYA6653T56oOWED1YiJvQ/zh-cn_image_0000002214704573.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=81CDAE82132702EABC836F0EC00C9124C0B8CABD09CA39D55B46EC2ED2F9D30B)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/m4Whjx7CQymUOYSltVALqA/zh-cn_image_0000002179498328.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB8CA66ABDC9B6A46E994BCF7A02C64A0CD3955D90D4F83498994C0EF0684BF9)

