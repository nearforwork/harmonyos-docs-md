# 相机设备查询与获取常见问题

**Q：** **使用[getSupportedCameras](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getsupportedcameras)接口获取相机设备时，获得的后置相机有且仅有一个广角的，无法指定其他类型的后置相机。**

**另外，如何获取USB相机、分布式相机等外部相机？**

**A** ：解决方案如下：

1. 如何获取相机设备？
   * [getSupportedCameras](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getsupportedcameras)：可通过该接口获取到当前设备能支持的相机设备列表，开发者可根据自己业务需要通过参数去筛选合适的相机设备，起流拍摄。从API23开始，该接口无法查询到分布式相机。
   * [getCameraDevices](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getcameradevices23)：开发者可通过参数限定直接查询业务需要的相机设备列表。从API23开始，有需要分布式相机的开发者可使用该接口，通过指定ConnectionType为CAMERA_CONNECTION_REMOTE来查找分布式相机设备。
   * [getCameraDevice](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getcameradevice18)：该接口从API18开始开放，开发者可以通过接口查找指定相机设备。


2. 如何筛选合适的相机设备？ 可以通过[CameraPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-e#cameraposition)（相机位置，前置/后置）和[ConnectionType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-e#connectiontype)（连接方式，内置/USB连接/分布式摄像头）两个参数来筛选业务需要的相机设备，然后起流拍摄。

   例如在自拍场景，可以选取CameraPosition为CameraPosition.CAMERA_POSITION_FRONT的相机设备初始化资源、起流拍摄。如果需要使用USB/分布式相机，则可以通过ConnectionType参数选取指定的相机设备。
3. 其他补充说明：

* 如何获取物理相机？ 可通过[getCameraDevices](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getcameradevices23)接口，指定接口参数的connectType为ConnectionType.CAMERA_CONNECTION_BUILT_IN，所获取的就是内置物理相机。但是在部分机型上该接口可能查询到的为空集，即表示当前机型无法获取物理相机。

  对于无法获取物理相机的设备，只能通过[getSupportedCameras](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getsupportedcameras)接口获取逻辑相机。一台设备上可能存在多个内置物理相机，但是通过接口最多只能查询到两个逻辑相机，即前置和后置相机，无法显式指定具体使用哪颗后置相机。
* 如何使用USB相机/分布式相机起流拍摄？

  ```ts
  private selectDevice(manager: camera.CameraManager) {
    const cameras = manager.getCameraDevices(
      camera.CameraPosition.CAMERA_POSITION_UNSPECIFIED,
      [],
      camera.ConnectionType.CAMERA_CONNECTION_REMOTE);
    let device = cameras.find((value) => {
      return value.hostDeviceType === camera.HostDeviceType.GLASSES;
    });
    if (!device) {
      throw new Error('未找到可用相机');
    }
    return device;
  }
  ```

  以选择分布式相机（华为眼镜的相机）为例，设备选择的核心代码如上，使用getCameraDevices接口查询所有分布式相机，再从设备列表中选择hostDeviceType为GLASSES的设备初始化相机资源，然后起流拍摄即可。后续的初始化资源、起流拍摄的过程与使用内置相机的流程完全一致，可参考：[拍照实践(ArkTS)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/camera-shooting-case)。

  分布式相机是指在同一个无线组网环境中的相机设备，可能是另一台手机或者平板设备。API23之后，如想使用分布式相机，需要通过getCameraDevices接口去查找相机设备，将接口入参connectType指定为ConnectionType.CAMERA_CONNECTION_REMOTE即可。后续初始化、起流拍摄的流程也与内置相机流程一致。

  需要注意的是，并非所有搭载相机的华为设备都能作为远端设备被识别到，目前已知支持调用的远端设备类型包括PHONE、TABLET和GLASSES，详见[HostDeviceType](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-camera-e?docScope=all#hostdevicetype15)，其他类型的远端设备即便能被识别到，也无法显式指定调用其相机。如果对更多类型的远端相机调用感兴趣，可关注官网版本更新说明以及CameraKit相关接口文档。

  如果接口返回的设备列表中不存在CAMERA_CONNECTION_USB_PLUGIN/CAMERA_CONNECTION_REMOTE的设备，则说明当前设备不支持对应的外接USB相机或分布式相机设备。
* 如何理解getCameraDevices接口的入参type？ 在支持调用物理相机的设备上，通过getCameraDevices接口去发现相机时，可以指定types参数来定向查找广角/超广角/长焦/带景深信息的相机设备，如果查询列表为空则表示当前设备上不存在对应类型的相机。

  注：当前getCameraDevice接口的type入参仅支持传入CameraType.CAMERA_TYPE_DEFAULT，因此无法通过该接口定向查找某一类型的内置相机，即便该设备支持调用物理相机。
* PC上探测到外接设备之后，能否通过外接设备的商品传播名去选择设备？ 外接设备分为两种，即USB连接的相机（CAMERA_CONNECTION_USB_PLUGIN）和分布式相机（CAMERA_CONNECTION_REMOTE）。USB连接的相机可以通过cameraId字段拿到相机的商品传播名，分布式相机则可以通过hostDeviceName字段获取对应相机设备的传播名，但需注意，非分布式相机的hostDeviceName字段为空。

上述三个接口优缺点对比情况如下表：

|接口|优点|缺点|推荐应用场景|
|:-------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:--------------------|:---------------------------------|
|[getSupportedCameras](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getsupportedcameras)|可以查询所有非分布式相机设备|无法查询分布式相机；需从列表中手动筛选设备|所有不涉及分布式相机的场景|
|[getCameraDevice](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getcameradevice18)|可以根据参数查询特定相机设备|感知不到全部设备|仅适用于特定场景（如自拍场景，指定查询前置摄像头，查询不到直接退出）|
|[getCameraDevices](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-cameramanager#getcameradevices23)|可以根据参数查询特定相机设备列表；可查询到分布式相机|感知不到全部设备；需从列表中手动筛选设备|同getCameraDevice，尤其是分布式相机应用场景|

