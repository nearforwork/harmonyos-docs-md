# 应用屏幕旋转行为异常的定位与解决

## 问题现象

场景一：设备开启旋转锁定，但应用内页面仍跟随传感器自动旋转。

场景二：同一应用在不同设备型号上屏幕旋转表现不一致。例如应用在折叠设备A上可正常旋转，在折叠设备B上不旋转。

## 背景知识

* 应用主窗口的显示方向通过Orientation枚举值表示，可通过setPreferredOrientation接口设置。本问题涉及的关键枚举值如下：
  * AUTO_ROTATION_LANDSCAPE（日志中对应数值7）：跟随传感器自动横屏旋转，不受控制中心旋转开关控制。
  * AUTO_ROTATION_LANDSCAPE_RESTRICTED：受限的自动横屏旋转，受控制中心旋转开关控制。
* module.json5配置文件中abilities标签的orientation字段用于声明Ability的显示方向，例如auto_rotation_unspecified表示受控制中心旋转开关控制、由系统判定的自动旋转。
* 若应用未显式配置orientation字段，系统默认使用unspecified，旋转行为由系统判定，且系统会根据设备形态（直板机/折叠机/平板）和系统版本采取不同的默认行为。

## 定位过程

场景一：

1. 检查[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)的orientation字段设置是否正确。
2. 在日志中搜索关键字setWindowOrientation或SetPreferredOrientation，如果发现有setWindowOrientation: 7 Succeeded.或OnSetPreferredOrientation end, window [xxxx, xxxx] orientation=7信息，则说明应用将主窗口的显示方向属性设置为AUTO_ROTATION_LANDSCAPE。 **AUTO_ROTATION_LANDSCAPE为Orientation枚举值之一，若日志结果为其他枚举值，可参考背景知识。**

   ```txt
   com.examp....ittoggle I  setWindowOrientation: 7 Succeeded., %{public}s
   ```

   ```txt
   SetRequestedOrientation(1869): id: 1167 lastReqOrientation: 1 target: 7 state: 2
   [invalidDomain][]: OnSetPreferredOrientation end, window [1167, rrsp0] orientati
   ```

场景二：

1. 检查[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)的orientation字段，确认应用是否显式配置了该属性。
2. 在API Version 26环境下，在不同设备型号上分别运行同一应用，对比屏幕旋转表现；若旋转表现不一致且未显式配置orientation属性，则可判定为不同设备型号对默认旋转策略的解释存在差异。

## 分析结论

场景一：

* 在[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)的orientation字段设置不合理，导致旋转锁定失效。
* 应用设置主窗口的显示方向属性为AUTO_ROTATION_LANDSCAPE，不受控制中心的旋转开关控制。

场景二：

* [module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中未显式配置orientation属性。当该属性缺失时，系统使用默认值unspecified，即旋转策略由系统自行判断，系统会根据设备形态（直板机/折叠机/平板）和系统版本采取不同的默认行为。
* 折叠设备A与折叠设备B虽同为折叠形态，但系统侧对未指定orientation时的默认旋转判定逻辑存在差异，导致应用在折叠设备A上可正常旋转，在折叠设备B上不旋转。

## 修改建议

场景一：

* 根据实际需求设置合理的字段，例如设置为auto_rotation_unspecified受开关控制且由系统判定的自动旋转。
* 使用[setPreferredOrientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setpreferredorientation9)将主窗口的显示方向属性设置为AUTO_ROTATION_LANDSCAPE_RESTRICTED。

场景二：

若需保持不同设备上旋转行为一致，需要应用侧适配并设计对应的旋转策略：

* 方案一：通过在module.json5中显式配置orientation属性，指定一致的旋转策略。
* 方案二：在需要指定旋转策略的页面中，调用[setPreferredOrientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-window#setpreferredorientation9)指定页面级的旋转策略。

