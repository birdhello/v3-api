## 媒体

### 音频

#### setInnerAudioOption

```JS
    setInnerAudioOption(Object object)
```

设置 InnerAudioContext 的播放选项。设置之后对当前游戏全局生效

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|默认值|是否必填|说明|
|:--|:--|:--|:--|:--|
|mixWithOther|boolean|true|否|是否与其他音频混播，设置为 true 之后，不会终止其他应用的音频|
|obeyMuteSwitch|boolean|true|否|（仅在 iOS 生效）是否遵循静音开关，设置为 false 之后，即使是在静音模式下，也能播放声音|
|speakerOn|boolean|true|否|true 代表用扬声器播放，false 代表听筒播放|
|success|function||否|接口调用成功的回调函数|
|fail|function||否|接口调用失败的回调函数|
|complete|function||否|接口调用结束的回调函数|

#### createInnerAudioContext

```JS
    InnerAudioContext createInnerAudioContext()
```

创建内部 audio 上下文 InnerAudioContext 对象

__*返回值*__

- InnerAudioContext: 返回 InnerAudioContext 实例，具体说明见下图

__InnerAudioContext 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|src|string|音频资源的地址，用于直接播放|
|startTime|number|开始播放的位置（单位 s），默认为 0|
|autoplay|number|是否自动开始播放，默认为 false|
|loop|number|是否循环播放，默认为 false|
|volume|number|音量。范围 0~1。默认为 1|
|playbackRate|number|播放速度。范围 0.5~2.0。默认为 1 （仅支持 android）|
|duration|number|当前音频的长度（单位 s），只读属性。只有在当前有合法的 src 时返回|
|currentTime|number|当前音频的播放位置（单位 s）,只读属性。只有在当前有合法的 src 时返回，时间保留小数点后 6 位|
|paused|number|当前是是否暂停或停止状态，只读属性|
|buffered|number|音频缓冲的时间点，只读属性。仅保证当前播放时间点到此时间点内容已缓冲|

#### InnerAudioContext.destroy

```JS
    InnerAudioContext.destroy()
```

销毁当前实例

#### InnerAudioContext.offCanplay

```JS
    InnerAudioContext.offCanplay(function callback)
```

取消音频进入可以播放状态事件的监听

__*参数*__

- function callback: 音频进入可以播放状态的事件的回调函数


#### InnerAudioContext.offEnded

```JS
    InnerAudioContext.offEnded(function callback)
```

取消音频自然播放至结束事件的监听

__*参数*__

- function callback: 音频自然播放至结束的事件的回调函数

#### InnerAudioContext.offError

```JS
    InnerAudioContext.offError(function callback)
```

取消音频播放错误事件的监听

__*参数*__

- function callback: 音频播放错误事件的回调函数

#### InnerAudioContext.offPause

```JS
    InnerAudioContext.offPause(function callback)
```
取消音频暂停事件的监听

__*参数*__

- function callback: 音频暂停事件的回调函数

#### InnerAudioContext.offPlay

```JS
    InnerAudioContext.offPlay(function callback)
```

取消音频播放事件的监听

__*参数*__

- function callback: 音频播放事件的回调函数

#### InnerAudioContext.offSeeked

```JS
    InnerAudioContext.offSeeked(function callback)
```

取消音频完成跳转操作事件的监听

__*参数*__

- function callback: 音频完成跳转操作的事件的回调函数

#### InnerAudioContext.offSeeking

```JS
    InnerAudioContext.offSeeking(function callback)
```

取消监听音频进行跳转操作的事件

__*参数*__

- function callback: 音频进行跳转操作的事件的回调函数

#### InnerAudioContext.offStop

```JS
    InnerAudioContext.offStop(function callback)
```

取消音频停止事件的监听

__*参数*__

- function callback: 音频停止事件的回调函数

#### InnerAudioContext.offTimeUpdate

```JS
    InnerAudioContext.offTimeUpdate(function callback)
```

取消音频播放进度更新事件的监听

__*参数*__

- function callback: 音频播放进度更新事件的回调函数

#### InnerAudioContext.offWaiting

```JS
    InnerAudioContext.offWaiting(function callback)
```

取消监听音频加载中事件

__*参数*__

- function callback: 音频加载中事件的回调函数

#### InnerAudioContext.onCanplay

```JS
    InnerAudioContext.onCanplay(function callback)
```

监听音频进入可以播放状态的事件。但不保证后面可以流畅播放

__*参数*__

- function callback: 音频进入可以播放状态的事件的回调函数

#### InnerAudioContext.onEnded

```JS
    InnerAudioContext.onEnded(function callback)
```

监听音频自然播放至结束的事件

__*参数*__

- function callback: 音频自然播放至结束的事件的回调函数

#### InnerAudioContext.onError

```JS
    InnerAudioContext.onError(function callback)
```

监听音频播放错误事件

__*参数*__

- function callback: 音频播放错误事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回音频播放错误的信息

__res 的属性说明__

|属性|类型|说明|
|:--|:--|:--|
|errMsg|string|错误消息|
|errCode|number|错误码，具体的合法值见下图|

__errCode 的合法值说明__

|值|说明|
|:--|:--|
|10001|系统错误|
|10002|网络错误|
|10003|文件错误|
|10004|格式错误|
|-1|未知错误|

#### InnerAudioContext.onPause

```JS
    InnerAudioContext.onPause(function callback)
```

监听音频暂停事件

__*参数*__

- function callback: 音频暂停事件的回调函数


#### InnerAudioContext.onPlay

```JS
    InnerAudioContext.onPlay(function callback)
```

监听音频播放事件

__*参数*__

- function callback: 音频播放事件的回调函数

#### InnerAudioContext.onSeeked

```JS
    InnerAudioContext.onSeeked(function callback)
```

监听音频完成跳转操作的事件

__*参数*__

- function callback: 音频完成跳转操作的事件的回调函数

#### InnerAudioContext.onSeeking

```JS
    InnerAudioContext.onSeeking(function callback)
```

监听音频进行跳转操作的事件

__*参数*__

- function callback: 音频进行跳转操作的事件的回调函数

#### InnerAudioContext.onStop

```JS
    InnerAudioContext.onStop(function callback)
```

监听音频停止事件

__*参数*__

- function callback: 音频停止事件的回调函数

#### InnerAudioContext.onTimeUpdate

```JS
    InnerAudioContext.onTimeUpdate(function callback)
```

监听音频播放进度更新事件

__*参数*__

- function callback: 音频播放进度更新事件的回调函数

#### InnerAudioContext.onWaiting

```JS
    InnerAudioContext.onWaiting(function callback)
```

监听音频加载中事件

当音频因为数据不足，需要停下来加载时会触发

__*参数*__

- function callback: 音频加载中事件的回调函数

#### InnerAudioContext.pause

```JS
    InnerAudioContext.pause()
```

暂停

暂停后的音频再播放会从暂停处开始播放

#### InnerAudioContext.play

```JS
    InnerAudioContext.play()
```

播放

#### InnerAudioContext.seek

```JS
    InnerAudioContext.seek(number position)
```

跳转到指定位置

__*参数*__

- number position: 跳转的时间，单位 s。精确到小数点后 3 位，即支持 ms 级别精确度

#### InnerAudioContext.stop

```JS
    InnerAudioContext.stop()
```

停止

停止后的音频再播放会从头开始播放

### 视频

#### createVideo

```JS
Video createVideo()
```

创建一个视频对象

***返回值***

- Video: 视频对象

#### Video

***Video的属性说明***

| 属性                   | 类型       | 默认值   | 权限 | 说明                                                         |
| ---------------------- | ---------- | -------- | ---- | ------------------------------------------------------------ |
| autoplay               | boolean    | false    | 读写 | 视频是否自动播放                                             |
| currentTime            | number     | 0        | 读写 | 视频的当前播放位置, 单位为秒(s), 合理值范围为 [0, duration]; 若无视频源则取值为 0; 若是直播则无法通过设置该属性进行视频跳转 |
| defaultPlaybackRate(*) | number     | 1.0      | 读写 | 视频的默认播放速度, 在 src 之前赋值才生效, 合理值范围为 [0.1, 16] |
| duration               | number     | NaN      | 读   | 视频总时长, 单位为秒(s); 若是没有指定视频源, 则取值为NaN; 若是直播, 取值为 Infinity |
| ended                  | boolean    | false    | 读   | 当前是否已经播放结束                                         |
| error                  | object     | null     | 读   | 为最近一次的错误返回一个错误信息对象                         |
| live                   | boolean    | false    | 读   | 是否为直播                                                   |
| loop                   | boolean    | false    | 读写 | 视频循环播放                                                 |
| muted                  | bollean    | false    | 读写 | 视频静音状态                                                 |
| obeyMuteSwitch         | boolean    | false    | 读写 | 视频是否遵循系统静音开关设置(仅iOS)                          |
| paused                 | boolean    | false    | 读   | 当前是否处于暂停状态                                         |
| playbackRate(*)        | number     | 1.0      | 读写 | 视频的播放速度, 在 src 之后赋值才生效, 合理值范围为 [0.1, 16] |
| played                 | TimeRanges | null     | 读   | 当前视频已播放的时间范围                                     |
| instanceID       		 | number     | 0        | 读   | 视频播放器实例唯一ID                                           |
| preload                | string     | metadata | 读写 | 视频预加载策略, 合法值为 <br />(1)”none“: 不预加载任何内容<br />(2)“metadata”：当加载的内容足够解析出 metadata 时, 即停止加载<br />(3)"auto": 尽可能多的加载内容 <br />(4)空值 "": auto 值的同义词<br />**注意:** <br />(1) preload == none 时, 不校验 src<br />(2) preload == none 时, 不加载非自定义封面 |
| seeking                | boolean    | false    | 读   | 当前是否正在 seek                                            |
| src                    | string     | 空字符串 | 读写 | 视频源                                                       |
| videoHeight            | number     | 0        | 读   | 视频的固有高度                                               |
| videoWidth             | number     | 0        | 读   | 视频的固有宽度                                               |
| volume                 | number     | 1        | 读写 | 音量, 合理值范围为 [0.0, 1.0]                                |

***属性说明***：

1. ***error***: error 表示最近一次错误的信息, 如果没有错误则为 null

   ***Object error 属性说明***

   | 属性    | 类型   | 说明     |
   | :------ | :----- | :------- |
   | code    | number | 错误代码 |
   | message | String | 错误描述 |

   其中, error.code 合法取值如下表

   | 名称                        | 取值 | 说明                              |
   | :-------------------------- | :--- | --------------------------------- |
   | MEDIA_ERR_NONE              | 0    | 正常                              |
   | MEDIA_ERR_ABORTED           | 1    | 当获取视频内容过程被终止          |
   | MEDIA_ERR_NETWORK           | 2    | 当下载时发生错误                  |
   | MEDIA_ERR_DECODE            | 3    | 当解码时发生错误                  |
   | MEDIA_ERR_SRC_NOT_SUPPORTED | 4    | video 的 src 指向不支持的资源类型 |

2. ***videoHeight & videoWidth***: 视频的固有尺寸, 以像素为单位

   (1)显示封面时, videoHeiht 、videoWidth 为封面的长宽

   (2)显示视频内容时, videoHeiht 、videoWidth 为视频内容的长宽

   loadedmetadata 事件之后，videoHeight、videoWidth 中任意一个属性变化则会触发一个 resize 事件

##### Video.offAbort

```JS
Video.offAbort(function callback)
```

取消注册监听视频播放中断事件

__*参数*__

- function callback: 监听视频播放中断事件的无参回调函数

##### Video.offCanplay

```JS
Video.offCanplay(function callback)
```

取消注册监听视频内容能被播放事件

__*参数*__

- function callback: 监听视频内容能被播放事件的无参回调函数

##### Video.offDuratioffChange

```JS
Video.offDuratioffChange(function callback)
```

取消注册监听视频时长变化事件

__*参数*__

- function callback: 监听视频时长变化事件的无参回调函数

##### Video.offEnded

```JS
Video.offEnded(function callback)
```

取消注册监听视频播放结束事件

__*参数*__

- function callback: 监听视频播放结束事件的无参回调函数

##### Video.offError

```JS
Video.offError(function callback)
```

取消注册监听 Video 错误事件

__*参数*__

- function callback: 监听 Video 错误事件的无参回调函数

##### Video.offLoadStart

```JS
Video.offLoadStart(function callback)
```

取消注册监听开始加载视频内容事件

__*参数*__

- function callback: 监听开始加载视频内容事件的无参回调函数

##### Video.offLoadedMetadata

```JS
Video.offLoadedMetadata(function callback)
```

取消注册监听 metadata 内容已被加载事件

__*参数*__

- function callback: 监听 metadata 内容已被加载事件的无参回调函数

##### Video.offLoadedData

```JS
Video.offLoadedData(function callback)
```

取消注册监听视频第一帧数据被加载事件

__*参数*__

- function callback: 监听视频第一帧数据被加载事件的无参回调函数

##### Video.offPlay

```JS
Video.offPlay(functioff callback)
```

取消注册监听视频开始播放事件

__*参数*__

- function callback: 监听视频开始播放事件的无参回调函数

##### Video.offPlaying

```JS
Video.offPlaying(functioff callback)
```

取消注册监听视频正在播放事件

__*参数*__

- function callback: 监听视频正在播放事件的无参回调函数

##### Video.offPause

```JS
Video.offPause(function callback)
```

取消注册监听视频暂停事件

__*参数*__

- function callback: 监听视频暂停事件的无参回调函数

##### Video.offProgress

```JS
Video.offProgress(function callback)
```

取消注册监听视频加载进度事件

__*参数*__

- function callback: 监听视频加载进度事件的回调函数

##### Video.offRateChange

```JS
Video.offRateChange(function callback)
```

取消注册监听视频播放速率变化事件

__*参数*__

- function callback: 监听视频播放速率变化事件的无参回调函数

##### Video.offResize

```JS
Video.offResize(function callback)
```

取消注册监听视频固有尺寸变化事件

__*参数*__

- function callback: 监听视频固有尺寸变化事件的无参回调函数

##### Video.offSeeking

```JS
Video.offSeeking(function callback)
```

取消注册监听视频播放跳转事件

__*参数*__

- function callback: 监听视频播放跳转事件的无参回调函数

##### Video.offSeeked

```JS
Video.offSeeked(function callback)
```

取消注册监听视频播放跳转完成事件

__*参数*__

- function callback: 监听视频播放跳转完成事件的无参回调函数

##### Video.offTimeUpdate

```JS
Video.offTimeUpdate(function callback)
```

取消注册监听视频播放进度更新事件

__*参数*__

- function callback: 监听视频播放进度更新事件的回调函数

##### Video.offVolumeChange

```JS
Video.offVolumeChange(function callback)
```

取消注册监听视频音量变化事件

__*参数*__

- function callback: 监听视频音量变化事件的无参回调函数

##### Video.offWaiting

```JS
Video.offWaiting(function callback)
```

取消注册监听视频播放等待事件

__*参数*__

- function callback: 监听视频播放等待事件的无参回调函数

##### Video.onAbort

```JS
Video.onAbort(function callback)
```

注册监听视频播放中断事件

***参数***

- function callback: 监听视频播放中断事件的无参回调函数

##### Video.onCanplay

```JS
Video.onCanplay(function callback)
```

注册监听视频能被播放事件, 在 currentTime 指定的播放位置上

***参数***

- function callback: 监听视频能被播放事件的无参回调函数

##### Video.onDurationChange

```JS
Video.onDurationChange(function callback)
```

注册监听视频时长变化事件, 当 duration 发生变化时触发

***参数***

- function callback: 监听视频时长变化事件的无参回调函数

##### Video.onEnded

```JS
Video.onEnded(function callback)
```

注册监听视频播放结束事件

***参数***

- function callback: 监听视频播放结束事件的无参回调函数

##### Video.onError

```JS
Video.onError(function callback)
```

注册监听 Video 错误事件

***参数***

- function callback: 监听 Video 错误事件的回调函数

***callback 回调函数的参数***

- Object res: 返回当前错误信息, 既 Video.error

##### Video.onLoadStart

```JS
Video.onLoadStart(function callback)
```

注册监听开始加载视频内容事件

***参数***

- function callback: 监听开始加载视频内容事件的无参回调函数

##### Video.onLoadedMetadata

```JS
Video.onLoadedMetadata(function callback)
```

注册监听 metadata 内容已被加载事件

***参数***

- function callback: 监听 metadata 内容已被加载事件的无参回调函数

##### Video.onLoadedData

```JS
Video.onLoadedData(function callback)
```

注册监听视频第一帧数据被加载事件

***参数***

- function callback: 监听视频第一帧数据被加载事件的无参回调函数

##### Video.onPlay

```JS
Video.onPlay(function callback)
```

注册监听视频开始播放事件, 因调用 Video.play() 函数或者 Video.autoplay 属性引发的 paused = false 变化时触发

***参数***

- function callback: 监听视频开始播放事件的无参回调函数

##### Video.onPlaying

```JS
Video.onPlaying(function callback)
```

注册监听视频正在播放事件, 事件在播放准备开始时（之前被暂停或者由于数据缺乏被暂缓）被触发

***参数***

- function callback: 监听视频正在播放事件的无参回调函数

##### Video.onPause

```JS
Video.onPause(function callback)
```

注册监听视频暂停事件, 当属性 paused 变为 true 时触发

***参数***

- function callback: 监听视频暂停事件的无参回调函数

##### Video.onProgress

```JS
Video.onProgress(function callback)
```

注册监听视频内容加载进度事件

***参数***

- function callback: 监听视频内容加载进度事件的回调函数

***callback 回调函数参数***

- Object res

| 属性     | 类型       | 说明                   |
| :------- | :--------- | :--------------------- |
| bufferedTime | number | 当前缓冲时间, 单位为秒       |
| duration | number     | 视频的总时长, 单位为秒 |

##### Video.onRateChange

```JS
Video.onRateChange(function callback)
```

注册监听视频播放速率变化事件, 当 playbackRate 发生变化时触发

***参数***

- function callback: 监听视频播放速率变化事件的无参回调函数

##### Video.onResize

```JS
Video.onResize(function callback)
```

注册监听视频固有尺寸变化事件, 当 videoWidth、videoHeight 任意一个属性发生变化时触发

***参数***

- function callback: 监听视频固有尺寸变化事件的无参回调函数

##### Video.onSeeking

```JS
Video.onSeeking(function callback)
```

注册监听视频播放跳转事件, 当 seek 操作开始时触发

***参数***

- function callback: 监听视频播放跳转事件的无参回调函数

##### Video.onSeeked

```JS
Video.onSeeked(function callback)
```

注册监听视频播放跳转完成事件, 当 seek 操作结束时触发

***参数***

- function callback: 监听视频播放跳转完成事件的无参回调函数

##### Video.onTimeUpdate

```JS
Video.onTimeUpdate(function callback)
```

注册监听视频播放进度更新事件

***参数***

- function callback: 监听视频播放进度更新事件的回调函数

***callback回调函数的参数***

- Object res

| 属性        | 类型   | 说明                     |
| :---------- | :----- | :----------------------- |
| currentTime | number | 当前的播放位置, 单位为秒 |
| duration    | number | 视频的总时长, 单位为秒   |

##### Video.onVolumeChange

```JS
Video.onVolumeChange(function callback)
```

注册监听视频音量变化事件, 当 volume 发生变化时触发

***参数***

- function callback: 监听视频音量变化事件的无参回调函数

##### Video.onWaiting

```JS
Video.onWaiting(function callback)
```

注册监听视频播放等待事件, 当加载的视频内容不足以播放导致播放暂停时触发

***参数***

- function callback: 监听视频播放等待事件的无参回调函数

##### Video.destroy

```JS
Video.destroy()
```

销毁视频实例。将停止 Video 实例当前所有正在进行的工作，回收实例所使用的所有资源，同时不应该继续使用该实例。

***参数***

- 无

***返回值***

- 无

##### Video.play

```JS
Video.play(Object object)
```

播放视频

***参数***

- Object object

  | 属性     | 类型     | 必填 | 说明                                             |
  | :------- | :------- | :--- | :----------------------------------------------- |
  | success  | function | 否   | 接口调用成功的回调函数                           |
  | fail     | function | 否   | 接口调用失败的回调函数                           |
  | complete | function | 否   | 接口调用结束的回调函数（调用成功、失败都会执行） |

***返回值***

- 无

##### Video.pause

```JS
Video.pause(Object object)
```

暂停视频

***参数***

- Object object

  | 属性     | 类型     | 必填 | 说明                                             |
  | :------- | :------- | :--- | :----------------------------------------------- |
  | success  | function | 否   | 接口调用成功的回调函数                           |
  | fail     | function | 否   | 接口调用失败的回调函数                           |
  | complete | function | 否   | 接口调用结束的回调函数（调用成功、失败都会执行） |

##### Video.stop

```JS
Video.stop(Object object)
```

停止视频

***参数***

- Object object

  | 属性     | 类型     | 必填 | 说明                                             |
  | :------- | :------- | :--- | :----------------------------------------------- |
  | success  | function | 否   | 接口调用成功的回调函数                           |
  | fail     | function | 否   | 接口调用失败的回调函数                           |
  | complete | function | 否   | 接口调用结束的回调函数（调用成功、失败都会执行） |

***返回值***

- 无

#### TimeRanges

Video.played 属性的类型; 一个 TimeRanges 对象包含一个或多个时间段, 其中每个时间段都由一个起始时间, 一个终止时间组成

***TimeRanges 的属性说明***

| 属性   | 类型   | 说明         |
| :----- | :----- | :----------- |
| length | number | 时间段的个数 |

##### TimeRanges.start

```JS
number TimeRanges.start(number index)
```

获取指定索引的时间段的起始时间, 返回值为时间偏移量, 单位为秒(s)

***参数***

- number index: 想要得到哪一个时间段的起始时间

***返回值***

- number: 距视频起点的时间偏移量, 单位为秒(s)

##### TimeRanges.end

```JS
number TimeRanges.end(number index)
```

获取指定索引的时间段的终止时间, 返回值为时间偏移量, 单位为秒(s)

***参数***

- number index: 想要得到哪一个时间段的终止时间

***返回值***

- number: 距视频起点的时间偏移量, 单位为秒(s)

***TimeRanges对象遵循的规范***

TimeRanges 中的每一个时间段符合以下规定:

- 数组中的 Range 对象是有序的
- TimeRanges.start(index + 1) > TimeRanges.start(index)
- TimeRanges.start(index ) <= TimeRanges.end(index)

换句话说, TimeRanges 中的 Range 是有序的, 不重叠, 不接触(相邻的 Range 被合并成一个更大的Range); 一个 Range 可以是空的(只表示某一个时刻)