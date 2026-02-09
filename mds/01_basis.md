## 基础

### 系统

#### getSystemInfoSync

```JS
    Object getSystemInfoSync()
```

**支持版本: (core 版本 >= 1.1.0)**

获取系统信息

是 `getSystemInfo` 的同步方法

__*返回值*__

- Object: 返回系统信息

__系统信息的属性说明__

| 属性                     | 键值类型    | 说明                      | 最低版本  | 备注                         |
|:---------------------- |:------- |:----------------------- |:----- | -------------------------- |
| brand                  | string  | 手机品牌                    |       |                            |
| model                  | string  | 手机型号                    |       |                            |
| pixelRatio             | number  | 设备像素比                   |       |                            |
| screenWidth            | number  | 屏幕宽度                    |       |                            |
| screenHeight           | number  | 屏幕高度，单位px               |       |                            |
| windowWidth            | number  | 可使用窗口宽度，单位px            |       |                            |
| windowHeight           | number  | 可使用窗口高度，单位px            |       |                            |
| statusBarHeight        | number  | 状态栏的高度，单位px             |       | 鸿蒙平台上，请使用getSystemInfo获取该值 |
| language               | string  | 系统语言                    |       |                            |
| coreVersion            | string  | 客户端基础库版本                |       |                            |
| system                 | string  | 操作系统版本                  |       |                            |
| platform               | string  | 客户端平台                   |       |                            |
| cameraAuthorized       | boolean | 是否有摄像头权限                | 2.0.0 |                            |
| locationAuthorized     | boolean | 是否有定位权限                 | 2.0.0 |                            |
| microphoneAuthorized   | boolean | 是否有麦克风权限                | 2.0.0 |                            |
| notificationAuthorized | boolean | 是否有通知权限                 | 2.0.0 |                            |
| locationEnabled        | boolean | 地理位置系统开关是否打开            | 2.0.0 |                            |
| wifiEnabled            | boolean | Wi-Fi 系统开关是否打开          | 2.0.0 |                            |
| safeArea               | Object  | 在竖屏正方向下的安全区域, window坐标系 | 1.6.0 | 鸿蒙平台上，请使用getSystemInfo获取该值 |

__*safeArea 属性的属性说明*__

| 属性     | 键值类型   | 说明                |
|:------ |:------ |:----------------- |
| left   | number | 安全区域左上角横坐标，单位逻辑像素 |
| right  | number | 安全区域右下角横坐标，单位逻辑像素 |
| top    | number | 安全区域左上角纵坐标，单位逻辑像素 |
| bottom | number | 安全区域右下角纵坐标，单位逻辑像素 |
| width  | number | 安全区域的宽度，单位逻辑像素    |
| height | number | 安全区域的高度，单位逻辑像素    |

#### getSystemInfo

```JS
    getSystemInfo(Object object)
```

获取系统信息

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

| 属性       | 键值类型     | 是否必填 | 说明          |
|:-------- |:-------- |:---- |:----------- |
| success  | function | 否    | 接口调用成功的回调函数 |
| fail     | function | 否    | 接口调用失败的回调函数 |
| complete | function | 否    | 接口调用结束的回调函数 |

__*success 回调函数的参数*__

- Object res: 返回系统信息

__系统信息的属性说明__

| 属性                     | 键值类型    | 说明             | 最低版本  |
|:---------------------- |:------- |:-------------- |:----- |
| brand                  | string  | 手机品牌           |       |
| model                  | string  | 手机型号           |       |
| pixelRatio             | number  | 设备像素比          |       |
| screenWidth            | number  | 屏幕宽度，单位px      |       |
| screenHeight           | number  | 屏幕高度，单位px      |       |
| windowWidth            | number  | 可使用窗口宽度，单位px   |       |
| windowHeight           | number  | 可使用窗口高度，单位px   |       |
| statusBarHeight        | number  | 状态栏的高度，单位px    |       |
| language               | string  | 系统语言           |       |
| coreVersion            | string  | 客户端基础库版本       |       |
| system                 | string  | 操作系统版本         |       |
| platform               | string  | 客户端平台          |       |
| cameraAuthorized       | boolean | 是否有摄像头权限       | 2.0.0 |
| locationAuthorized     | boolean | 是否有定位权限        | 2.0.0 |
| microphoneAuthorized   | boolean | 是否有麦克风权限       | 2.0.0 |
| notificationAuthorized | boolean | 是否有通知权限        | 2.0.0 |
| locationEnabled        | boolean | 地理位置系统开关是否打开   | 2.0.0 |
| wifiEnabled            | boolean | Wi-Fi 系统开关是否打开 | 2.0.0 |
| safeArea               | Object  | 在竖屏正方向下的安全区域, window坐标系   | 1.6.0 |

__*safeArea 属性的属性说明*__

| 属性     | 键值类型   | 说明                |
|:------ |:------ |:----------------- |
| left   | number | 安全区域左上角横坐标，单位逻辑像素 |
| right  | number | 安全区域右下角横坐标，单位逻辑像素 |
| top    | number | 安全区域左上角纵坐标，单位逻辑像素 |
| bottom | number | 安全区域右下角纵坐标，单位逻辑像素 |
| width  | number | 安全区域的宽度，单位逻辑像素    |
| height | number | 安全区域的高度，单位逻辑像素    |

### 生命周期

#### onShow

```JS
    onShow(function callback)
```

监听小游戏回到前台的事件

__*参数*__

- function callback: 小游戏回到前台的事件的回调函数

#### onHide

```JS
    onHide(function callback)
```

监听小游戏隐藏到后台事件

锁屏、按 HOME 键退到桌面等操作会触发此事件

__*参数*__

- function callback: 小游戏隐藏到后台事件的回调函数

#### offShow

```JS
    offShow(function callback)
```

取消小游戏回到前台事件的监听

__*参数*__

- function callback: 小游戏回到前台事件的回调函数

#### offHide

```JS
    offHide(function callback)
```

取消小游戏隐藏到后台事件的监听

锁屏、按 HOME 键退到桌面、显示在聊天顶部等操作会触发此事件

__*参数*__

- function callback: 小游戏隐藏到后台事件的回调函数

#### getLaunchOptionsSync

```JS
    Object getLaunchOptionsSync()
```

返回小游戏的启动参数

__*返回值*__

- Object: 返回小游戏的启动参数，支持返回数据的类型有限

__支持以下类型的返回值__

- undefined
- string
- JSON object
- JSON array

具体的意义请参考渠道启动参数说明

#### exitApplication

```JS
    exitApplication(Object object)
```

退出当前小游戏

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

| 属性       | 键值类型          | 是否必填 | 说明                                          |
|:-------- |:------------- |:---- |:------------------------------------------- |
| data     | string/object | 否    | 退出游戏时返回的数据，<br/>交给应用处理，<br/>Object类型会转为JSON |
| success  | function      | 否    | 接口调用成功的回调函数                                 |
| fail     | function      | 否    | 接口调用失败的回调函数                                 |
| complete | function      | 否    | 接口调用结束的回调函数                                 |

### 应用级事件

#### onError

```JS
    onError(function callback)
```

监听全局错误事件

__*参数*__

- function callback: 全局错误事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回监听全局的错误信息

__*监听全局的错误信息的属性说明*__

| 属性      | 键值类型   | 说明     |
|:------- |:------ |:------ |
| message | string | 错误     |
| stack   | string | 错误调用堆栈 |

#### offError

```JS
    offError(function callback)
```

取消全局错误事件的监听

__*参数*__

- function callback: 全局错误事件的回调函数

#### onAudioInterruptionBegin

```JS
    onAudioInterruptionBegin(function callback)
```

监听音频中断开始事件

以下场景会触发此事件：闹钟、电话、FaceTime 通话。此事件触发后，小游戏内所有音频会暂停

__*参数*__

- function callback：音频中断开始事件的回调函数

#### onAudioInterruptionEnd

```JS
    onAudioInterruptionEnd(function callback)
```

监听音频中断结束事件

在收到 `onAudioInterruptionBegin` 事件之后，小游戏内所有音频会暂停，收到此事件之后才可再次播放成功

__*参数*__

- function callback: 音频中断结束事件的回调函数

#### offAudioInterruptionBegin

取消音频中断开始事件的监听

__*参数*__

- function callback : 音频中断开始事件的回调函数

#### offAudioInterruptionEnd

```JS
    offAudioInterruptionEnd(function callback)
```

取消音频中断结束事件的监听

__*参数*__

- function callback：音频中断结束事件的回调函数

### 触摸事件

#### onTouchStart

```JS
    onTouchStart(function callback)
```

监听开始触摸事件

__*参数*__

- function callback: 开始触摸事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回触摸事件

__*触摸事件的属性说明*__

| 属性             | 键值类型                | 说明           |
|:-------------- |:------------------- |:------------ |
| touches        | Array.&lt;Touch&gt; | 当前所有触摸点的列表   |
| changedTouches | Array.&lt;Touch&gt; | 触发此次事件的触摸点列表 |
| timeStamp      | number              | 事件触发时的时间戳    |

#### onTouchMove

```JS
    onTouchMove(function callback)
```

监听触点移动事件

__*参数*__

- function callback: 触点移动事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回触摸事件

__*触摸事件的属性说明*__

| 属性             | 键值类型                | 说明           |
|:-------------- |:------------------- |:------------ |
| touches        | Array.&lt;Touch&gt; | 当前所有触摸点的列表   |
| changedTouches | Array.&lt;Touch&gt; | 触发此次事件的触摸点列表 |
| timeStamp      | number              | 事件触发时的时间戳    |

#### onTouchEnd

```JS
    onTouchEnd(function callback)
```

监听触摸结束事件

__*参数*__

- function callback: 触摸结束事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回触摸事件

__*触摸事件的属性说明*__

| 属性             | 键值类型                | 说明           |
|:-------------- |:------------------- |:------------ |
| touches        | Array.&lt;Touch&gt; | 当前所有触摸点的列表   |
| changedTouches | Array.&lt;Touch&gt; | 触发此次事件的触摸点列表 |
| timeStamp      | number              | 事件触发时的时间戳    |

#### onTouchCancel

```JS
    onTouchCancel(function callback)
```

监听触点失效事件

__*参数*__

- function callback: 触点失效事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回触摸事件

__*触摸事件的属性说明*__

| 属性             | 键值类型                | 说明           |
|:-------------- |:------------------- |:------------ |
| touches        | Array.&lt;Touch&gt; | 当前所有触摸点的列表   |
| changedTouches | Array.&lt;Touch&gt; | 触发此次事件的触摸点列表 |
| timeStamp      | number              | 事件触发时的时间戳    |

#### offTouchStart

```JS
    offTouchStart(function callback)
```

取消开始触摸事件的监听

__*参数*__

- function callback: 开始触摸事件的回调函数

#### offTouchMove

```JS
    offTouchMove(function callback)
```

取消触点移动事件的监听

__*参数*__

- function callback: 触点移动事件的回调函数

#### offTouchEnd

```JS
    offTouchEnd(function callback)
```

取消触摸结束事件的监听

__*参数*__

- function callback: 触摸结束事件的回调函数

#### offTouchCancel

```JS
    offTouchCancel(function callback)
```

取消触点失效事件的监听

__*参数*__

- function callback: 触点失效事件的回调函数

#### Touch

```JS
    Touch
```

触摸点

只用于触摸事件中回调函数的形参

__*Touch 的属性说明*__

| 属性         | 键值类型   | 说明                                                                               |
|:---------- |:------ |:-------------------------------------------------------------------------------- |
| identifier | number | Touch 对象的唯一标识符，只读属性。一次触摸动作(我们值的是手指的触摸)在平面上移动的整个过程中, 该标识符不变。可以根据它来判断跟踪的是否是同一次触摸过程 |
| screenX    | number | 触点相对于可见视区左边沿的 X 坐标                                                               |
| screenY    | number | 触点相对于可见视区左边沿的 Y 坐标                                                               |
| clientX    | number | 触点相对于可见视区左边沿的 X 坐标                                                               |
| clientY    | number | 触点相对于可见视区左边沿的 Y 坐标                                                               |

### 性能

#### getPerformance

```JS
    Performance getPerformance()
```

获取性能管理器

*返回值*

- Performance: 返回性能管理器对象

#### Performance

性能管理器

#### Performance.now

```JS
    Performance.now()
```

可以获取当前时间以毫秒为单位的时间戳

#### triggerGC

```JS
   triggerGC()
```

加快触发 JavaScript VM 进行（垃圾回收），GC 时机是由 JavaScript VM 来控制的，并不能保证调用后马上触发 GC。

### 分包加载

#### loadSubpackage

```JS
    LoadSubpackageTask loadSubpackage(Object object)
```

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

| 属性       | 键值类型     | 是否必填 | 说明                         |
|:-------- |:-------- |:---- |:-------------------------- |
| name     | string   | 是    | 分包的名字或入口，<br/>需要和分包配置中的值对应 |
| success  | function | 否    | 接口调用成功的回调函数                |
| fail     | function | 否    | 接口调用失败的回调函数                |
| complete | function | 否    | 接口调用结束的回调函数                |

*返回值*

- LoadSubpackageTask: 加载分包任务实例，用于获取分包加载状态

#### LoadSubpackageTask

```JS
    LoadSubpackageTask
```

用于获取分包加载状态

__*方法*__

- onProgressUpdate: 监听分包加载进度变化事件

#### LoadSubpackageTask.onProgressUpdate

```JS
    LoadSubpackageTask.onProgressUpdate(function callback)
```

__*参数*__

- function callback: 监听事件的回调函数

__*callback 回调函数的参数*__

| 属性                        | 键值类型   | 说明                    |
|:------------------------- |:------ |:--------------------- |
| progress                  | number | 分包下载进度百分比             |
| totalBytesWritten         | number | 已经下载的数据长度，单位 Bytes    |
| totalBytesExpectedToWrite | number | 预期需要下载的数据总长度，单位 Bytes |

### 调试

#### setEnableDebug

```JS
    setEnableDebug(Object object)
```

***支持版本: (core 版本 >= 1.2.0)***

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|默认值|说明|
|:--|:--|:--|:--|:--|:--|
|enableDebug|boolean|是||是否打开调试|
|success|function|否||接口调用成功的回调函数|
|fail|function|否||接口调用失败的回调函数|
|complete|function|否||接口调用结束的回调函数（调用成功、失败都会执行）|

#### console

向调试面板中打印日志

console 是一个全局对象，可以直接访问

#### console.debug

```JS
    console.debug()
```

向调试面板中打印 debug 日志

#### console.error

```JS
    console.error()
```

向调试面板中打印 error 日志

#### console.info

```JS
    console.info()
```

向调试面板中打印 info 日志

#### console.log

```JS
    console.log()
```

向调试面板中打印 log 日志

#### console.warn

```JS
    console.warn()
```

向调试面板中打印 warn 日志

### 定时器

#### clearInterval

```JS
   clearInterval(number intervalID)
```

可取消由 setInterval() 方法设置的定时器

__*参数*__

- number intervalID: 要取消的定时器的 ID

#### clearTimeout

```JS
   clearTimeout(number timeoutID)
```

可取消由 setTimeout() 方法设置的定时器

__*参数*__

- number timeoutID: 要取消的定时器的 ID

#### setInterval

```JS
   number setInterval(function callback, number delay, any rest)
```

设定一个定时器，按照指定的周期（以毫秒计）来执行注册的回调函数

__*参数*__

- function callback: 回调函数

- number delay: 执行回调函数之间的时间间隔，单位 ms

- any rest: param1, param2, ..., paramN 等附加参数，它们会作为参数传递给回调函数

__*返回值*__

- number: 定时器的编号。这个值可以传递给 clearInterval 来取消该定时

#### setTimeout

```JS
    number setTimeout(function callback, number delay, any rest)
```

设定一个定时器，在定时到期以后执行注册的回调函数

__*参数*__

- function callback: 回调函数

- number delay: 延迟的时间，函数的调用会在该延迟之后发生，单位 ms

- any rest: param1, param2, ..., paramN 等附加参数，它们会作为参数传递给回调函数

__*返回值*__

- number: 定时器的编号。这个值可以传递给 clearTimeout 来取消该定时
