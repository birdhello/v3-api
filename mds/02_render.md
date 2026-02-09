## 渲染

### 画布

#### createCanvas

```JS
    Canvas createCanvas()
```

**支持版本: (core 版本 >= 2.0.0)**

创建一个画布对象

__*返回值*__

- Canvas: 画布对象

__*画布对象的属性说明*__

|属性|键值类型|说明|
|:--|:--|:--|
|width|number|画布的宽度|
|height|number|画布的高度|

#### Canvas.getContext

```JS
    RenderingContext Canvas.getContext(string contextType, Object contextAttribute)
```

获取画布对象的绘图上下文

同一个画布只能获取到一种绘图上下文
- 当使用 webgl 或 webgl2 上下文时：
  1. 当前绘图上下文对应的画布能够显示在屏幕上
  2. 若存在多个画布，其他的画布再去获取 webgl 绘图上下文，会返回空对象
  3. 由于 WebGL 的绘制与屏幕的宽高有关，所以当前渲染上下文对应的画布的 width 与 height 属性无法被修改
- 当使用 2d 上下文时：
  1. 通过当前绘图上下文绘制的内容，只能被存储在内存中
  2. 当前绘图上下文对应的画布的 width 与 height 属性可以被修改

__*参数*__

- string contextType: 需要获取的上下文类型，合法值如下

__contextType 合法值说明__

|值|说明|
|:--|:--|
|2d|2d 绘图上下文|
|webgl|webgl 绘图上下文|
|experimental-webgl|webgl 绘图上下文|
|webgl2|webgl2 绘图上下文|
|experimental-webgl2|webgl2 绘图上下文|

- Object contextAttributes: webgl 或 webgl2 上下文属性。对 `contextType` 为 `2d` 时无效

__contextAttributes 的属性说明__

|属性|类型|默认值|说明|
|:--|:--|:--|:--|
|alpha|boolean|true|是否包含 alpha 缓冲区|
|depth|boolean|true|如果这个值为 `true` 绘制缓冲区包含一个深度至少为16位的缓冲区|
|stencil|boolean|true|如果这个值为 `true` 绘制缓冲区包含一个深度至少为8位的模版缓冲区|
|antialias|boolean|false|是否开启抗锯齿|
|preserveDrawingBuffer|boolean|false|如果这个值为 `true` 缓冲区将不会被清除，会保存下来，直到被清除或被使用者覆盖|

__*返回值*__

- RenderingContext: 绘图上下文

#### Canvas.toDataURL

```JS
    string Canvas.toDataURL(string type, string encoderOptions)
```

返回一个 data URI 格式的字符串

如果画布的高度或宽度是0，那么会返回字符串 `"data:,"`

如果传入的类型非 `“image/png”`，但是返回的值以 `“data:image/png”` 开头，那么该传入的类型是不支持的

__*参数*__

- string type: `[可选]` 图片格式，默认为 image/png

- string encoderOptions: `[可选]` 在指定图片格式为 image/jpeg 的情况下，可以从 0 到 1 的区间内选择图片的质量。如果超出取值范围，将会使用默认值 0.92。其他参数会被忽略

__*返回值*__

- string: 返回 data URI 格式的字符串

#### Canvas.toTempFilePath

```JS
    Canvas.toTempFilePath(Object object)
```

将当前画布上的绘制内容保存为一个临时文件

__*参数*__

- Object object: 传入参数,具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|默认值|说明|
|:--|:--|:--|:--|:--|
|x|number|否|0|截取 canvas 的左上角横坐标|
|y|number|否|0|截取 canvas 的左上角纵坐标|
|width|number|否|canvas的宽度|截取 canvas 的宽度|
|height|number|否|canvas的高度|截取 canvas 的高度|
|destWidth|number|否|canvas 的宽度|目标文件的宽度，会将截取的部分拉伸或压缩至该数值;仅当 fileType 为 jpg 时有效|
|destHeight|number|否|canvas 的高度|目标文件的高度，会将截取的部分拉伸或压缩至该数值;仅当 fileType 为 jpg 时有效|
|fileType|string|否|png|目标文件的类型，仅支持png, jpg|
|quality|number|否|1.0|jpg图片的质量，仅当 fileType 为 jpg 时有效。取值范围为 0.0（最低）- 1.0（最高），不含 0。不在范围内时当作 1.0|
|success|function|否||接口调用成功的回调函数|
|fail|function|否||接口调用失败的回调函数|
|complete|function|否||接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res：  返回临时文件信息

__临时文件信息的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|tempFilePath|string|canvas 生成的临时文件路径 (本地路径)|

#### Canvas.toTempFilePathSync

```JS
    string Canvas.toTempFilePathSync(Object object)
```

将当前画布的绘制内容保存为一个临时文件

是 `Canvas.toTempFilePath` 的同步版本。
webgl context 只支持在渲染循环里操作( context 2d 不受此限制), 在 `requestAnimationFrame` 的回调函数调用本 API 即可保证运行在渲染循环中

__*参数*__

- Object object: 传入参数,具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|默认值|说明|
|:--|:--|:--|:--|:--|
|x|number|否|0|截取 canvas 的左上角横坐标|
|y|number|否|0|截取 canvas 的左上角纵坐标|
|width|number|否|canvas的宽度|截取 canvas 的宽度|
|height|number|否|canvas的高度|截取 canvas 的高度|
|destWidth|number|否|canvas 的宽度|目标文件的宽度，会将截取的部分拉伸或压缩至该数值;仅当 fileType 为 jpg 时有效|
|destHeight|number|否|canvas 的高度|目标文件的高度，会将截取的部分拉伸或压缩至该数值;仅当 fileType 为 jpg 时有效|
|fileType|string|否|png|目标文件的类型，仅支持png, jpg|
|quality|number|否|1.0|jpg图片的质量，仅当 fileType 为 jpg 时有效。取值范围为 0.0（最低）- 1.0（最高），不含 0。不在范围内时当作 1.0|

__*返回值*__

- string: canvas 生成的临时文件路径 (本地路径)

#### RenderingContext

```JS
    RenderingContext
```

画布对象的绘图上下文

必须通过下列其中之一获取：
  - 通过 `Canvas.getContext('2d')` 接口可以获取 `CanvasRenderingContext2D` 对象
  - 通过 `Canvas.getContext('webgl')` 或 `Canvas.getContext('experimental-webgl')` 接口可以获取到 `WebGLRenderingContext` 对象
  - 通过 `Canvas.getContext('webgl2')` 或 `Canvas.getContext('experimental-webgl2')` 接口可以获取到 `WebGL2RenderingContext` 对象

__2d 接口支持情况__

支持 [HTMl Canvas2D Context](https://www.w3.org/TR/2dcontext/) 定义的大部分属性、方法

__WebGL 接口支持情况__

支持 [WebGL 1.0](https://www.khronos.org/registry/webgl/specs/latest/1.0/) 和 [WebGL 2.0](https://www.khronos.org/registry/webgl/specs/latest/2.0/) 定义的属性、方法、常量。支持的扩展，具体见下表

__*支持的扩展*__
- ANGLE_instanced_arrays
- EXT_blend_minmax
- EXT_color_buffer_half_float
- EXT_color_buffer_float
- EXT_float_blend
- EXT_sRGB
- EXT_texture_filter_anisotropic
- OES_element_index_uint
- OES_fbo_render_mipmap
- OES_texture_float
- OES_texture_float_linear
- OES_texture_half_float
- OES_texture_half_float_linear
- OES_vertex_array_object
- WEBGL_compressed_texture_astc
- WEBGL_compressed_texture_etc1
- WEBGL_compressed_texture_etc
- WEBGL_compressed_texture_pvrtc
- WEBGL_compressed_texture_s3tc
- WEBGL_compressed_texture_s3tc_srgb
- WEBGL_color_buffer_float
- WEBGL_depth_texture

### 帧率

#### setPreferredFramesPerSecond

```JS
    setPreferredFramesPerSecond(number fps)
```

修改渲染帧率

默认渲染帧率为 60 帧每秒。修改后，requestAnimationFrame 的回调频率会发生改变

*参数*

- number fps: 帧率，有效范围 1 - 60

#### cancelAnimationFrame

```JS
    cancelAnimationFrame(number requestID)
```

取消由 `requestAnimationFrame` 添加到计划中的动画帧请求

__*参数*__

number requestID: 先前调用 `requestAnimationFrame` 方法时返回的请求 ID

#### requestAnimationFrame

```JS
    number requestAnimationFrame(function callback)
```

在下一次重绘之前，执行回调函数的动画帧请求

__*参数*__

function callback: 执行的回调函数

__返回值__

number: 返回请求 ID

### 字体

#### loadFont

```JS
    string  loadFont(string path)
```

***支持版本: (core 版本 >= 1.2.0)***

加载自定义字体文件

__*参数*__

string path: 字体文件路径。支持本地路径、代码包路径

__返回值__

string: 如果加载字体成功，则返回字体 family 值，否则返回 null

#### getTextLineHeight

```JS
    Number getTextLineHeight(Object object)
```

***支持版本: (core 版本 >= 1.0.2)***

获取一行文本的行高

__*参数*__

- Object object：传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|默认值|说明|
|:--|:--|:--|:--|:--|
|fontStyle|string|否|normal|字体样式|
|fontWeight|string|否|normal|字重|
|fontSize|number|否|16|字号|
|fontFamily|string|是||字体名称|
|text|string|是||文本的内容|
|success|function|否||接口调用成功的回调函数|
|fail|function|否||接口调用失败的回调函数|
|complete|function|否||接口调用结束的回调函数|

__*返回值*__

- Number: 返回文本的行高

### 图片

#### createImage

```JS
    Image createImage()
```

创建一个图片对象

__图片对象的属性说明__

|属性|类型|说明|
|:--|:--|:--|
|src|String|图片的 URL，</br>可以是网络图片地址，</br>也可以是用户文件或游戏包文件路径|
|width|number|图片的宽度|
|height|number|图片的高度|
|onload|function|图片加载完成后触发的回调函数|
|onerror|function|图片加载发生错误后触发的回调函数|

__*返回值*__

- Image: 创建出来的图片对象
