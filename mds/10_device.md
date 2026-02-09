## 设备

### 电量

#### getBatteryInfoSync

```JS
    Object getBatteryInfoSync()
```

**支持版本: (core 版本 >= 1.1.0)**

获取设备电池信息

`getBatteryInfo`的同步方法

__*返回值*__

- Object: 返回设备电池信息

__设备电池信息的属性说明__

|属性|键值类型|说明|最低版本|
|:--|:--|:--|:--|
|level|string|设备电量，范围 1 - 100|1.1.0|
|isCharging|boolean|是否正在充电中|1.1.0|

#### getBatteryInfo

```JS
    getBatteryInfo(Object object)
```

获取设备电池信息

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回设备电池信息

__设备电池信息的属性说明__

|属性|键值类型|说明|最低版本|
|:--|:--|:--|:--|
|level|string|设备电量，范围 1 - 100||
|isCharging|boolean|是否正在充电中|1.1.0|

### 剪贴板

#### setClipboardData

```JS
    setClipboardData(Object object)
```

设置系统剪贴板的内容

调用成功后，会弹出 toast 提示"内容已复制"

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|data|string|是|剪贴板的内容|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

#### getClipboardData

```JS
    getClipboardData(Object object)
```

获取系统剪贴板的内容

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回系统剪贴板数据

__系统剪贴板数据的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|data|string|剪贴板的内容|

### 网络

#### onNetworkStatusChange

```JS
    onNetworkStatusChange(function callback)
```

监听网络状态变化事件

__*参数*__

- function callback: 网络状态变化事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回网络状态变化信息

__网络状态变化信息的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|isConnected|boolean|当前是否有网络连接|
|networkType|string|网络类型|

__networkType 的合法值__

|值|说明|
|:--|:--|
|wifi|wifi 网络|
|2g|2g 网络|
|3g|3g 网络|
|4g|4g 网络|
|5g|5g 网络|
|unknown|Android 下不常见的网络类型|
|none|无网络|

#### offNetworkStatusChange

```JS
    offNetworkStatusChange(function callback)
```

取消网络状态变化事件的监听

参数为空，则取消所有的事件监听

__*参数*__

- function callback: 网络状态变化事件的回调函数

#### getNetworkType

```JS
    getNetworkType(Object object)
```

获取网络类型

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回系统剪贴板数据

__系统剪贴板数据的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|networkType|string|网络类型|

__networkType 的合法值__

|值|说明|
|:--|:--|
|wifi|wifi 网络|
|2g|2g 网络|
|3g|3g 网络|
|4g|4g 网络|
|5g|5g 网络|
|unknown|Android 下不常见的网络类型|
|none|无网络|

### 屏幕

#### setScreenBrightness

```JS
    setScreenBrightness(Object object)
```

设置屏幕亮度

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|value|number|是|屏幕亮度值，范围 0 ~ 1。0 最暗，1 最亮|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

#### setKeepScreenOn
```JS
    setKeepScreenOn(Object object)
```

设置是否保持常亮状态

仅在当前 runtime 生效，离开 runtime 后设置失效

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|keepScreenOn|boolean|是|是否保持屏幕常亮|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

#### onUserCaptureScreen

```JS
    onUserCaptureScreen(function callback)
```

**支持版本: (core 版本 >= 2.0.0)**

监听用户主动截屏事件

用户使用系统截屏按键截屏时触发，只能注册一个监听

__*参数*__

- function callback: 用户主动截屏事件的回调函数

__*callback 回调函数的参数*__

- String imgPath: 返回截屏生成图片的位置

#### getScreenBrightness

```JS
    getScreenBrightness(Object object)
```

获取屏幕亮度

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

### 加速计

#### stopAccelerometer

```JS
    stopAccelerometer(Object object)
```

停止监听加速度数据

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

#### startAccelerometer

```JS
    startAccelerometer(Object object)
```

开始监听加速度数据

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|默认值|是否必填|说明|
|:--|:--|:--|:--|:--|
|interval|string|normal|否|监听加速度数据回调函数的执行频率|
|type|string|accelerationIncludingGravity|否|是否携带重力 accelerationIncludingGravity表示携带重力，acceleration表示不携带重力 |
|success|function||否|接口调用成功的回调函数|
|fail|function||否|接口调用失败的回调函数|
|complete|function||否|接口调用结束的回调函数|

__interval 的合法值__

|值|说明|
|:--|:--|
|game|适用于更新游戏的回调频率，在 20ms/次 左右|
|ui|适用于更新 UI 的回调频率，在 60ms/次 左右|
|normal|普通的回调频率，在 200ms/次 左右|

#### onAccelerometerChange

```JS
    onAccelerometerChange(function callback)
```

监听加速度数据事件

频率根据 startAccelerometer() 的 interval 参数, 接口调用后会自动开始监听

__*参数*__

- function callback：加速度数据事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回加速度数据

__加速度数据的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|x|number|X 轴|
|y|number|Y 轴|
|z|number|Z 轴|

#### offAccelerometerChange

```JS
    offAccelerometerChange(function callback)
```

取消加速度数据事件的监听

参数为空，则取消所有的事件监听

__*参数*__

- function callback: 加速度数据事件的回调函数

### 罗盘

#### stopCompass

```JS
    stopCompass(Object object)
```

停止监听罗盘数据

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

#### startCompass

```JS
    startCompass(Object object)
```

开始监听罗盘数据

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

#### onCompassChange

```JS
    onCompassChange(function callback)
```

监听罗盘数据变化事件

频率：5 次/秒，接口调用后会自动开始监听，可使用 wx.stopCompass 停止监听

__*参数*__

- function callback: 罗盘数据变化事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回罗盘数据

__罗盘数据的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|direction|number|面对的方向度数|
|accuracy|number/string|精度|

#### offCompassChange

```JS
    offCompassChange(function callback)
```

**支持版本: (core 版本 >= 2.0.0)**

取消罗盘数据变化事件的监听

参数为空，则取消所有的事件监听

__*参数*__

- function callback: 罗盘数据变化事件的回调函数

### 转屏
#### onDeviceOrientationChange
```JS
    onDeviceOrientationChange(function callback)
```

监听横竖屏切换事件

__*参数*__

- function callback: 横竖屏切换事件的回调函数

__*callback 回调函数的参数*__

- Object res

|属性|类型|说明|
|:--|:--|:--|
|value|string|表示切换后的屏幕是横屏还是竖屏|

__value 的合法值__

|值|说明|
|:--|:--|
|portrait|竖屏正方向，以 HOME 键在屏幕下方为正方向|
|landscape|横屏正方向，以 HOME 键在屏幕右侧为正方向|
|landscapeReverse|横屏反方向，以 HOME 键在屏幕左侧为反方向|
|portraitReverse|竖屏反方向，以 HOME 键在屏幕上方为反方向|

#### offDeviceOrientationChange
```JS
    offDeviceOrientationChange(function callback)
```

取消监听横竖屏切换事件

__*参数*__

- function callback: 横竖屏切换事件的回调函数

### 振动

#### vibrateShort

```JS
    vibrateShort(Object object)
```

使手机发生较短时间的振动（40 ms）

在 iOS 平台上，iPhone 7 / 7 Plus 以下设备不生效

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

#### vibrateLong

```JS
    vibrateLong(Object object)
```

使手机发生较短时间的振动（400 ms）

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|