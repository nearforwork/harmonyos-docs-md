# Pura X系列内屏布局问题排查与解决

## Pura X内屏布局重叠

### 问题现象

应用在Pura X阔折叠的内屏打开时，页面文字等组件布局重叠，导致部分内容无法看清。

### 定位过程

1. 检查代码中是否使用getWindowWidthBreakpoint()与getWindowHeightBreakpoint()获取当前窗口断点，并存储在AppStorage中。
2. 检查代码中是否使用on('windowSizeChange')开启窗口尺寸变化的监听，并在监听的回调中重新获取断点，动态更新页面组件尺寸，布局。

### 分析结论

应用未使用getWindowWidthBreakpoint()与getWindowHeightBreakpoint()获取当前设备的断点，并根据不同断点进行组件的动态改变，导致在特殊机型Pura X内屏上显示时发生了重叠的现象。

### 修改建议

* 阔折叠与其他折叠屏屏幕尺寸差异较大，页面布局是不同的，如果使用display.isFoldable()等折叠机设备硬件相关接口做UX布局判断条件，将无法区分Pura X内屏与大折叠（或其他折叠设备）展开态。若以此为依据，使用相同的布局，可能导致页面留白、重叠等显示异常。
* 因此推荐采用响应式断点布局方案，确保在不同尺寸下都能提供完整的UI展示，具体可参考[官方示例](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)。

## Pura X Max内屏布局缩窄

### 问题现象

应用在Pura X Max内屏打开时，页面布局缩在宽度600vp的小区域内，显示效果不佳。

### 定位过程

检查应用是否针对Pura X Max内屏的宽高比和断点进行了布局适配。Pura X Max内屏横向断点为sm，宽度范围320-600vp，若应用未根据该断点范围调整布局，页面内容将缩在小宽度区域内。

### 分析结论

应用未针对Pura X Max内屏的断点范围进行布局适配，导致页面内容缩在宽度600vp的小区域内，显示效果不佳。

### 修改建议

参考[折叠屏应用适配指南](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-foldable-guide#section241814335915)进行页面布局适配，确保应用在Pura X Max内屏上能够正确铺满屏幕区域。

