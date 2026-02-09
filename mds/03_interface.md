## 界面

### 键盘

#### updateKeyboard

```JS
    updateKeyboard(Object object)
```

**支持版本: (core 版本 >= 1.4.0)**

更新键盘输入框的内容

只有当键盘处于拉起状态时才会产生效果

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|value|string|是|键盘输入框的当前值|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

#### showKeyboard

```JS
    showKeyboard(Object object)
```

显示键盘

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|defaultValue|string|否|键盘输入框显示的默认值<br/>默认为空字符串|
|maxLength|number|否|键盘中文本的最大长度<br/>默认值为 100|
|multiple|boolean|否|是否为多行输入<br/>默认值为 false|
|confirmHold|boolean|否|当点击完成时键盘是否收起<br/>false: 收起<br/>true: 不收起<br/>默认值为 true|
|confirmType|string|否|键盘右下角 confirm 按钮的类型<br/>支持的值为 done next search go send<br/>默认值为 done,合法值见下图|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

__confirmType 的合法值说明__

|值|说明|
|:--|:--|
|done|完成|
|next|下一个|
|search|搜索|
|go|前往|
|send|发送|

#### onKeyboardInput

```JS
    onKeyboardInput(function callback)
```

监听键盘输入事件

__*参数*__

- function callback: 监听事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回键盘输入的当前值

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|value|string|键盘输入的当前值|

#### onKeyboardConfirm

```JS
    onKeyboardConfirm(function callback)
```

监听用户点击键盘 Confirm 按钮时的事件

*参数*

- function callback: 监听事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回键盘输入的当前值

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|value|string|键盘输入的当前值|

#### onKeyboardComplete

```JS
    onKeyboardComplete(function callback)
```

监听键盘收起的事件

__*参数*__

- function callback: 监听键盘收起事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回键盘输入的当前值

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|value|string|键盘输入的当前值|

#### offKeyboardInput

```JS
    offKeyboardInput(function callback)
```

取消键盘输入事件的监听

__*参数*__

- function callback: 键盘输入事件的回调函数

#### offKeyboardConfirm

```JS
    offKeyboardConfirm(function callback)
```

取消键盘 Confirm 按钮的监听

__*参数*__

- function callback: 用户点击键盘 Confirm 按钮时的事件的回调函数

#### offKeyboardComplete

```JS
    offKeyboardComplete(function callback)
```

取消键盘收起事件的监听

*参数*

- function callback：监听键盘收起事件的回调函数

#### hideKeyboard

```JS
    hideKeyboard(Object object)
```

隐藏键盘

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

### 窗口

#### onWindowResize

```JS
    onWindowResize(function callback)
```

监听窗口尺寸变化的事件

__*参数*__

- function callback: 窗口尺寸变化事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回变化后的窗口尺寸

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|windowWidth|number|变化后的窗口宽度，单位 px|
|windowHeight|number|变化后的窗口高度，单位 px|

#### offWindowResize

```JS
    offWindowResize(function callback)
```

取消窗口尺寸变化事件的监听

__*参数*__

- function callback: 窗口尺寸变化事件的回调函数
