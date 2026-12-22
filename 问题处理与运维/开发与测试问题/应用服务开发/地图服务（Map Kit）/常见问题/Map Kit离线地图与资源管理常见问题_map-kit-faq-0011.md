# Map Kit离线地图与资源管理常见问题

**Q：应用在使用地图时，可能存在特殊环境无网络情况，Map Kit如何实现离线地图能力？**

**A：**HarmonyOS Next从API 20版本开始支持离线地图能力。

1. 手机打开"地图"应用，选择"我的"-"离线地图"-"地图资源管理"-"地区列表"，下载"全球基础包"，如果需要更详细的城市地图，可在"地区列表"页面下载指定城市的离线地图。
2. 开发应用时，按照[地图显示](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/map-presenting#地图显示)章节创建地图。应用运行后，在无网络情况下，自动使用步骤1下载的离线地图。
3. 如果自有地图瓦片资源，可通过本地加载瓦片图层方式加载对应地图瓦片数据，参考[本地加载](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-tile#本地加载)。

**Q：应用如何管理本机离线地图资源，查看已有的离线地图资源以及可下载的资源？**

**A：** 调用[openMapOfflineDataManagement](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-petalmaps#打开地图应用离线地图管理页面)接口，传入离线地图管理参数，可跳转到离线地图管理页面，查看本机已有的离线地图资源以及可下载的资源。若设备未安装花瓣地图，将跳转至花瓣地图下载页面。

