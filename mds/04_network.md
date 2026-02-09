## 网络

### XMLHttpRequest

支持标准的 XMLHttpRequest 功能，请查看 [XMLHttpRequest API 参考文档](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/XMLHttpRequest)。
`XMLHttpRequest.open` 实现跟标准不同，具体说明见下面

#### XMLHttpRequest.open

```JS
    XMLHttpRequest.open(method, url)
```

发起 HTTP(S) 网络请求

__*参数*__

- method：HTTP 请求方法，合法值见下表

- url: 发送请求的地址

__method 合法值说明__

|值|说明|
|:--|:--|
|get|HTTP 请求 GET|
|GET|HTTP 请求 GET|
|post|HTTP 请求 POST|
|POST|HTTP 请求 POST|
|put|HTTP 请求 PUT|
|PUT|HTTP 请求 PUT|
|delete|HTTP 请求 DELETE|
|DELETE|HTTP 请求 DELETE|

__*不支持的属性*__

- XMLHttpRequest.responseXML

### 下载

#### downloadFile

```JS
    downloadFile (Object object)
```

下载文件资源到本地

客户端直接发起一个 HTTP GET 请求，返回文件的本地文件路径。单次下载允许的最大文件为 50MB

__*参数*__

- Object object: 传入参数，具体说明见下图

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|url|string|是|下载资源的 url|
|header|Object|否|HTTP 请求的 Header，Header 中不能设置 Referer|
|timeout|number|否|超时时间，单位为毫秒|
|filePath|string|是|指定文件下载后存储的路径|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回下载信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|tempFilePath|string|临时文件路径。没有传入 `filePath` 指定文件存储路径时会返回，下载后的文件会存储到临时目录|
|filePath|string|用户文件路径。传入 `filePath` 时会返回，跟传入的 `filePath` 一致|
|statusCode|number|服务器返回的 HTTP 状态码|

__*返回值*__

- DownloadTask: 返回一个可以监听下载进度变化事件，以及取消下载任务的对象

#### DownloadTask.abort

```js
    DownloadTask.abort()
```

中断下载任务

#### DownloadTask.onProgressUpdate

```js
    DownloadTask.onProgressUpdate(function callback)
```

监听下载进度变化的事件

__*参数*__

- function callback: 下载进度变化事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回下载进度变化的信息

__res 的属性说明__

|属性|类型|说明|
|:--|:--|:--|
|progress|number|下载进度百分比|
|totalBytesWritten|number|已经下载的数据长度，单位 Bytes|
|totalBytesExpectedToWrite|number|预期需要下载的数据总长度，单位 Bytes|

#### DownloadTask.offProgressUpdate

```js
    DownloadTask.offProgressUpdate(function callback)
```

取消下载进度变化事件的监听

__*参数*__

- function callback: 下载进度变化事件的回调函数

#### DownloadTask.onHeadersReceived

```js
    DownloadTask.onHeadersReceived(function callback)
```

监听 HTTP Response Header 事件

会比请求完成事件更早

__*参数*__

- function callback: HTTP Response Header 事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回 HTTP Response Header 信息

|属性|类型|说明|
|:--|:--|:--|
|header|Object|开发者服务器返回的 HTTP Response Header|

#### DownloadTask.offHeadersReceived

```js
    DownloadTask.offHeadersReceived(function callback)
```

取消 HTTP Response Header 事件的监听

__*参数*__

- function callback: HTTP Response Header 事件的回调函数

```js
    DownloadTask.offHeadersReceived(function callback)
```

取消 HTTP Response Header 事件的监听

__*参数*__

- function callback： HTTP Response Header 事件的回调函数

### 上传

#### uploadFile

```JS
    uploadFile (Object object)
```

**支持版本: (core 版本 >= 1.2.0)**

将本地资源上传到服务器

客户端发起一个 HTTP(S) POST 请求，其中 content-type 为 multipart/form-data。

__*参数*__

- Object object:  传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|url|string|是|开发者服务器地址|
|filePath|string|是|要上传文件资源的路径|
|name|string|是|文件对应的 key，开发者在服务端可以通过这个 key 获取文件的二进制内容|
|header|Object|否|HTTP 请求的 Header，Header 中不能设置 Referer|
|formData|Object|否|HTTP 请求中其他额外的 form data|
|timeout|number|否|超时时间，单位为毫秒|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回上传文件的信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|data|string|开发者服务器返回的数据|
|statusCode|number|服务器返回的 HTTP 状态码|

__*返回值*__

- UploadTask: 返回一个可以监听上传进度变化事件，以及取消上传任务的对象

#### UploadTask.abort

```js
    UploadTask.abort()
```

中断上传任务

#### UploadTask.onProgressUpdate

```js
    UploadTask.onProgressUpdate(function callback)
```

监听上传进度变化事件

__*参数*__

- function callback: 上传进度变化事件的回调函数

__*callback 回调函数的参数*__

- Object res： 返回上传进度的信息

__res 的属性说明__

|属性|类型|说明|
|:--|:--|:--|
|progress|number|下载进度百分比|
|totalBytesSent|number|已经上传的数据长度，单位 Bytes|
|totalBytesExpectedToSend|number|预期需要上传的数据总长度，单位 Bytes|

#### UploadTask.offProgressUpdate

```js
    UploadTask.offProgressUpdate(function callback)
```

取消监听上传进度变化事件

__*参数*__

- function callback: 上传进度变化事件的回调函数

#### UploadTask.onHeadersReceived

```js
    UploadTask.onHeadersReceived(function callback)
```

监听 HTTP Response Header 事件

会比请求完成事件更早

__*参数*__

- function callback: HTTP Response Header 事件的回调函数

__*参数*__

- Object res: 返回 HTTP Response Header 的信息

__res 的属性说明__

|属性|类型|说明|
|:--|:--|:--|
|header|Object|开发者服务器返回的 HTTP Response Header|

#### UploadTask.offHeadersReceived

```js
    UploadTask.offHeadersReceived(function callback)
```

取消监听 HTTP Response Header 事件

__*参数*__

- function callback: HTTP Response Header 事件的回调函数

### WebSocket

支持标准的 [WebSocket 功能](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)。在此基础上，扩展了 `WebSocket` 的构造函数，具体见下面

```js
    WebSocket WebSocket(url, protocols, caFilePath, extensions)
```

构造函数返回一个 `WebSocket` 对象

__*参数*__
- string url: 要连接的 URL; 这应该是 WebSocket 服务器将响应的 URL

- string | Array&lt;string&gt; protocols: [可选] 一个协议字符串或者一个包含协议字符串的数组。这些字符串用于指定子协议，这样单个服务器可以实现多个 WebSocket 子协议（例如，您可能希望一台服务器能够根据指定的协议（protocol）处理不同类型的交互）。如果没有指定协议字符串，则为空字符串

- string caFilePath: [可选] 配置 wss 支持的自定义证书路径

- Object extensions: [可选] 扩展数据，具体说明见下图

__extensions 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|header|Object|否|HTTP Header，Header 中不能设置 Referer， 默认为 {}|
|tcpNoDelay|boolean|否|建立 TCP 连接的时候的 TCP_NODELAY 设置，默认为 false|
|perMessageDeflate|boolean|否|是否开启压缩扩展，默认为 false|
|timeout|number|否|超时时间，单位为毫秒，默认为 60000|

__*返回值*__

- WebSocket: 返回一个 `WebSocket` 对象。

### UDP 通信

#### createUDPSocket

```js
    UDPSocket createUDPSocket(Object object)
```

创建一个 UDP Socket 实例

__*参数*__

- Object object: 传入参数

__object 说明__

如果不传参数 object，默认创建 udp4 类型的对象，使用 IPv4 协议, 并且不进行地址重用。

如果传入参数 object 为字符串，则根据参数创建指定的 `UDPSocket` 类型，可用类型为 `udp4` (使用 IPv4 协议) 或者 `udp6` (使用 IPv6 协议)。

如果传入参数 object 为一个对象，可用属性如下：

|属性|属性类型|默认值|是否必填|说明|
|:--|:--|:--|:--|:--|
|type|string||是|创建的 UDPSocket 类型，为 udp4 或者 udp6||
|reuseAddr|boolean||是|是否允许在 bind 时重用端口|

__*返回值*__

- UDPSocket: 一个 `UDPSocket` 对象

#### UDPSocket

一个 UDP Socket 实例，默认使用 IPv4 协议。

#### UDPSocket.bind

```js
    number UDPSocket.bind(number port)
```

绑定一个系统随机分配的可用端口，或绑定一个指定的端口号

__*参数*__

- number port: 指定要绑定的端口号，不传则返回系统随机分配的可用端口

__*返回值*__

- number: 绑定成功的端口号

#### UDPSocket.close

```js
    UDPSocket.close()
```

关闭 UDP Socket 实例，相当于销毁。

在关闭之后，UDP Socket 实例不能再发送消息，每次调用 UDPSocket.send 将会触发错误事件，并且 message 事件回调函数也不会再也执行。

在 UDPSocket 实例被创建后将被 Native 强引用，保证其不被 GC。

在 UDPSocket.close 后将解除对其的强引用，让 UDPSocket 实例遵从 GC。

#### UDPSocket.connect

```js
    UDPSocket.connect(Object object)
```

预先连接到指定的 IP 和 port，需要配合 write 方法一起使用

__*参数*__

- Object object: 传入参数

__object 的属性说明__

|属性|属性类型|默认值|是否必填|说明|
|:--|:--|:--|:--|:--|
|address|string||是|要发消息的地址|
|port|number||是|要发送消息的端口号|

#### UDPSocket.offClose

```js
    UDPSocket.offClose(function callback)
```

取消监听关闭事件

__*参数*__

- function callback: 关闭事件的回调函数

#### UDPSocket.offError

```js
    UDPSocket.offError(function callback)
```

取消监听错误事件

__*参数*__

- function callback: 错误事件的回调函数

#### UDPSocket.offListening

```js
    UDPSocket.offListening(function callback)
```

取消监听开始监听数据包消息的事件

__*参数*__

- function callback: 开始监听数据包消息的事件的回调函数

#### UDPSocket.offMessage

```js
    UDPSocket.offMessage(function callback)
```

取消监听收到消息的事件

__*参数*__

- function callback: 收到消息的事件的回调函数

#### UDPSocket.onClose

```js
    UDPSocket.onClose(function callback)
```

监听关闭事件

__*参数*__

- function callback: 关闭事件的回调函数

#### UDPSocket.onError

```js
    UDPSocket.onError(function callback)
```

监听错误事件

__*参数*__

- function callback: 错误事件的回调函数

__callback 的参数说明__

|属性|属性类型|默认值|说明|
|:--|:--|:--|:--|
|code|number||错误码|
|errMsg|string||错误信息|

__错误码说明__

|错误码|错误信息|说明|
|:--|:--|:--|
|1||绑定错误|
|2||监听数据包消息错误|
|3||connect 调用错误|
|4||发送数据错误|
|5||接收数据错误|
|6||设置 TTL 错误|
|7||解析域名失败|

#### UDPSocket.onListening

```js
    UDPSocket.onListening(function callback)
```

监听开始监听数据包消息的事件

__*参数*__

- function callback: 开始监听数据包消息的事件的回调函数

#### UDPSocket.onMessage

```js
    UDPSocket.onMessage(function callback)
```

监听收到消息的事件

__*参数*__

- function callback: 收到消息的事件的回调函数

__callback 的参数说明__

__Object res__

|属性|属性类型|默认值|说明|
|:--|:--|:--|:--|
|message|ArrayBuffer||收到的消息|
|remoteInfo|Object||发送端地址信息|
|localInfo|Object||接收端地址信息|

__remoteInfo 的结构__

|属性|属性类型|默认值|说明|
|:--|:--|:--|:--|
|address|string||发送消息的 socket 的地址|
|family|string||使用的协议族，为 IPv4 或者 IPv6|
|port|number||端口号|
|size|number||message 的大小，单位：字节|

__localInfo 的结构__

|属性|属性类型|默认值|说明|
|:--|:--|:--|:--|
|address|string||发送消息的 socket 的地址|
|family|string||使用的协议族，为 IPv4 或者 IPv6|
|port|number||端口号|

#### UDPSocket.send

```js
    UDPSocket.send(Object object)
```

向指定的 IP 和 port 发送消息

__*参数*__

- Object object: 传入参数

__object 的属性说明__

|属性|属性类型|默认值|是否必填|说明|
|:--|:--|:--|:--|:--|
|address|string||是|要发消息的地址，可以是任意 IP 和域名|
|port|number||是|要发送消息的端口号|
|message|string/ArrayBuffer||是|要发送的数据|
|offset|number|0|否|发送数据的偏移量，仅当 message 为 ArrayBuffer 类型时有效|
|length|number|message.byteLength|否|发送数据的长度，仅当 message 为 ArrayBuffer 类型时有效|

#### UDPSocket.setTTL

```js
    UDPSocket.setTTL(number ttl)
```

设置 IP_TTL 套接字选项，用于设置一个 IP 数据包传输时允许的最大跳步数

__*参数*__

- number ttl: ttl 参数可以是 0 到 255 之间

#### UDPSocket.write

```js
    UDPSocket.write(Object object)
```

用法与 send 方法相同，如果没有预先调用 connect 则与 send 无差异，如果预先调用了 connect，则不会使用传入的地址和端口参数（注意，即使预先调用了 connect 也需要在本接口填入地址和端口参数，不可省略）