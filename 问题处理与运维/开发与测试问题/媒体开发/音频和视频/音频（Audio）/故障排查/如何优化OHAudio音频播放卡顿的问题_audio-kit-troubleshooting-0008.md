# 如何优化OHAudio音频播放卡顿的问题

## 问题现象

使用OHAudio native播放单声道采样为8000的单声道音频PCM，出现卡顿现象。示例代码如下：

```cpp
int32_t writeAudioData(OH_AudioRenderer* renderer, void* context, void* buffer, int32_t length){
  Audio* pAudio = (Audio*)context;
  AVData aVData;
  if (pAudio->pQueue->Pop(aVData)) {
    memcpy(buffer, aVData.frameBuffer, aVData.size);
    length = aVData.size;
    OH_LOG_INFO(LOG_APP, "这里播放音频length:%{public}d", length);
  }
  return 0;
}
```

## 定位过程

检查OH_AudioData_Callback_Result (*OH_AudioRenderer_OnWriteDataCallback)(OH_AudioRenderer* renderer, void* userData,void* audioData, int32_t audioDataSize)回调中往audioData中所填待播放数据长度是否是audioDataSize。

## 分析结论

缓存区间长度audioDataSize较大导致往audioData中所填待播放数据长度小于audioDataSize。过大的buffer会导致声音延迟增加，或者在所填充数据不足audioDataSize时出现噪音。

## 修改建议

* 可以通过调用OH_AudioStreamBuilder_SetFrameSizeInCallback将audioDataSize设为20ms音频数据对应的帧长。保证往audioData中填满audioDataSize长度的待播放数据，否则会导致音频服务播放杂音。
* 在使用OH_AudioRenderer_OnWriteDataCallback写入音频数据时，如果无法填满回调所需长度的数据，返回AUDIO_DATA_CALLBACK_RESULT_INVALID，系统不会处理该段音频数据，然后再次向应用请求数据，确认数据填满后返回AUDIO_DATA_CALLBACK_RESULT_VALID。

