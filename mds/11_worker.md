## Worker

### createWorker

```JS
    Worker createWorker(string scriptPath)
```

***支持版本: (core 版本 >= 2.0.0)***

创建一个 worker 线程

__*参数*__

- string scriptPath: worker 入口文件的路径，相对于 worker 源码目录的路径 。入口文件必须位于 worker 源码目录或子目录内，如果 worker 源码配置是具体文件，则入口文件必须和配置文件一致

__*返回值*__

- Worker: 返回 `Worker` 对象，具体说明见下面

__Worker 说明__

- Worker 线程最大并发数量限制为 1 个。创建下一个前请用 `Worker.terminate()` 结束当前 worker 线程
- Worker 内代码只能 `require` 指定 worker 路径内的文件，无法引用其它路径
- Worker 的入口文件由 `createWorker()` 时指定，开发者可动态指定 worker 入口文件
- Worker 线程的环境支持 Cocos Runtime JavaScript API 有限，具体的 API 见下面

__*支持的 Cocos Runtime JavaScript API*__

- clearTimeout
- clearInterval
- require
- setTimeout
- setInterval
- Worker.onMessage
- Worker.postMessage

### Worker.onMessage

```JS
    Worker.onMessage(function callback)
```

监听主线程/worker 线程向当前线程发送的消息的事件

__*参数*__

- function callback: 主线程/worker 线程向当前线程发送的消息的事件的回调函数

__*callback 回调函数的参数*__

- Object res: 返回主线程/worker 线程向当前线程发送的消息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|message|Object|主线程/worker 线程向当前线程发送的消息|

### Worker.postMessage

```JS
    Worker.postMessage(Object message)
```

向主线程/worker 线程发送的消息

__*参数*__

- Object message: 需要发送的消息，必须是一个可序列化的 JavaScript key-value 形式的对象

### Worker.terminate

```JS
    Worker.terminate()
```

结束当前 worker 线程

仅限在主线程 worker 对象上调用