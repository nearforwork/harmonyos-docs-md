# 坐标转换与定位偏差问题排查

**Q：除了[convertCoordinate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-functions#convertcoordinate)方法可以转换坐标，还有什么方式可以把WGS84坐标系转为GCJ02坐标系？**

**A：** 使用[rectifyCoordinate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-functions#rectifycoordinate)接口可以解决原始坐标与华为地图展示偏转的问题，且仅支持WGS84坐标系转为GCJ02坐标系。

**Q：convertCoordinateSync和rectifyCoordinate两种坐标纠偏接口有什么差异？**

**A：** [convertCoordinateSync](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-functions#convertcoordinatesync)接口仅固定的将输入坐标数据进行WGS84坐标系转GCJ02坐标系。[rectifyCoordinate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map-functions#rectifycoordinate)接口会判断输入坐标数据信息，自动决定是否进行坐标系转换纠偏，如应用涉及海外使用地图场景，建议使用该接口。

