# PDF预览缩略图展示常见问题

**Q：如何展示PDF的预览缩略图？场景为仿照华为文件管理选择的样式展示文件缩略图，尝试过使用WEB加载PDF的网络url路径，但没有对应的效果。**

**A**：实现方式如下：

* 当需要把预览PDF文档的一些页面转化为图片时，调用[pdfViewManager（PDF预览）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfviewmanage)中[getPagePixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfservice#getpagepixelmap)方法实现此功能，参考[PDF缩略图转换为图片](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pdf-pdfview-page2img)。
* 当需要PDF文档页面转换为图片，或将页面的指定区域转换为图片时，调用[pdfService（PDF服务）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfservice)中[getPagePixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfservice#getpagepixelmap)，[getAreaPixelMapWithOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfservice#getareapixelmapwithoptions)或[getCustomPagePixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfservice#getcustompagepixelmap)方法获取当前页面或者页面区域，这时获取的是[image.PixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-pixelmap)图像类型，参考[转换指定页面或指定区域为图片](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pdf-get-img)。

**Q：通过调用[getPagePixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfservice#getpagepixelmap)获取PixelMap时，看不到展示效果或比较模糊。**

**A** ：PDF文件的原始页面较小，可以调用[getCustomPagePixelMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfservice#getcustompagepixelmap)接口，通过指定宽高分辨率的方式获取页面数据，分辨率越高画面越清晰。

