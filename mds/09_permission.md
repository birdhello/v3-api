## 权限

### authorize

```JS
    authorize(Object object)
```

向用户发起授权请求

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|scope|string|是|需要获取权限的 scope，具体的说明请参考渠道对 scope 的说明|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

