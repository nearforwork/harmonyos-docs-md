# 视觉服务文档识别与表格提取常见问题

**Q：参考官方文档Vision Kit（场景化视觉服务）的[开发实例](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/vision-documentscanner#开发实例)，支持识别的文件类型配置了表格类型，生成的文件格式设置为JPEG格式，手机扫描表格后未生成EXCEL格式文档，如何解决？**

**A：**用手机对准表格扫描，预览界面左下角会出现"表格提取"按钮，需要点击"表格提取"按钮后才能进入表格提取页面，生成EXCEL格式文档。

若扫描表格后未出现"表格提取"按钮，可能存在以下原因：

supportType未配置表格类型。[DocumentScannerConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner#documentscannerconfig)的supportType默认值为[DocType.DOC]，仅包含文档类型，不包含表格类型。在此配置下扫描表格，控件只会走文档识别流程，不会出现"表格提取"按钮。根据使用场景选择配置方式：仅扫描表格生成Excel时，设置supportType为[DocType.SHEET]，识别时直接按表格处理，回调返回xlsx类型文件；同时扫描文档和表格时，设置supportType为[DocType.DOC, DocType.SHEET]，默认走文档识别流程，检测到表格时预览界面左下角弹出"表格提取"按钮，点击后进入表格提取页面生成Excel。

设备不支持表格提取。部分机型不支持表格提取功能，这是硬件能力差异。配置了DocType.SHEET但设备不支持时，该属性会回退为默认值。使用前须调用[isSheetDetectionSupported](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner#issheetdetectionsupported)方法检测设备是否支持，示例代码如下：

```ts
import {
  DocType, DocumentScanner, DocumentScannerConfig, SaveOption,
  FilterId, ShootingMode, DocumentScannerController
} from '@kit.VisionKit';

@Entry
@Component
struct DocScanPage {
  private docScanConfig: DocumentScannerConfig = new DocumentScannerConfig();

  aboutToAppear() {
    let controller: DocumentScannerController = new DocumentScannerController();
    let isSheetSupported: boolean = controller.isSheetDetectionSupported();
    if (isSheetSupported) {
      this.docScanConfig.supportType = [DocType.DOC, DocType.SHEET];
    } else {
      this.docScanConfig.supportType = [DocType.DOC];
    }
    this.docScanConfig.isGallerySupported = true;
    this.docScanConfig.maxShotCount = 3;
    this.docScanConfig.defaultFilterId = FilterId.ORIGINAL;
    this.docScanConfig.defaultShootingMode = ShootingMode.MANUAL;
    this.docScanConfig.isShareable = true;
    this.docScanConfig.originalUris = [];
  }

  build() {
    Column() {
      DocumentScanner({
        scannerConfig: this.docScanConfig,
        onResult: (code: number, saveType: SaveOption, uris: string[]) => {
          if (code === 200) {
            console.info(`DocScan`, `saveType: ${saveType}, uris: ${uris}`);
          }
        }
      }).size({ width: '100%', height: '100%' })
    }
  }
}
```

若isSheetDetectionSupported()返回false，则当前设备不支持表格提取功能，无法强制开启。文档扫描仅支持手机和平板设备。

**Q：HarmonyOS应用中调用文档扫描控件[DocumentScanner](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner#documentscanner)不能弹出按钮转换，将表格照片转换为EXCEL表格，如何解决？**

**A：** 设置[DocumentScannerConfig](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner#documentscannerconfig)的[DocType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner#doctype)属性仅为[DocType.SHEET]，然后识别时会作为表格去识别，回调返回的uri会是xlsx类型。设为[DocType.DOC,DocType.SHEET]，默认识别DOC，如果检测到有SHEET会在左下角显示表格提取，点击会跳转成表格提取预览流界面。

**Q：调用textRecognition.recognizeText进行文本识别，这个接口的服务配额是多少？**

**A：**配额是10000次/月。

**Q：如何检测设备是否支持表格提取功能？**

**A：** 调用[DocumentScannerController](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner#documentscannercontroller)的[isSheetDetectionSupported](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner#issheetdetectionsupported)方法检测当前设备是否支持表格提取。若返回false，则当前设备不支持表格提取功能，无法生成Excel格式文档。文档扫描控件仅支持手机和平板设备。

**Q：应用接入文档扫描控件[DocumentScanner](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner)后，扫描页偶尔加载不出来、界面一片白，如何解决？**

**A** ：根据[文档扫描开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/vision-documentscanner)的约束与限制，文档扫描控件不允许被其他组件或窗口遮挡，扫描页面上叠加半透明引导遮罩、悬浮按钮、Dialog等，都会导致底层[UIExtensionAbility](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-uiextensionability)加载失败、界面一片白。扫描页保持控件区域干净即可。控件仅支持手机和平板设备，接入前可用[canIUse](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-syscap)('SystemCapability.AI.Component.DocScan')兜底校验设备是否支持。

**Q：文档扫描控件扫描完成、点击"完成"按钮后，onResult回调一直不触发、扫描结果拿不到，如何解决？**

**A** ：文档扫描控件底层是[UIExtensionAbility](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-uiextensionability)，承载控件的页面一旦从导航栈pop，UIExtensionAbility会跟着销毁，[onResult](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vision-document-scanner)回调随之丢失。点击"完成"按钮的瞬间如果业务侧立即pop()，就会出现收不到结果的情况。正确做法是把退页动作放进onResult回调里，拿到uris处理完再退。code为-1表示用户主动取消（无结果返回），不是异常，可以在这个分支执行退页。onResult返回的uris是临时文件，需要立即复制进应用沙箱，否则下次启动文件就失效了。saveType可区分结果是JPG/PDF还是表格的Excel，DOC和SHEET的保存选项互相独立。

