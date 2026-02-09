## 其他

### 功能状态

#### getFeature

```JS
    number getFeature(string key)
```

**支持版本: (core 版本 >= 1.3.2)**

用于兼容性判断

具体说明请参考《Cocos Game Runtime Core Features 说明文档》

__*参数*__

- string key：功能的 key，合法值请参考《Cocos Game Runtime Core Features 说明文档》

__*返回值*__

- number：返回功能是否可用的信息，合法值见下图

__返回值的合法值__

|返回值|说明|
|:--|:--|
|-1|无效的 key|
|0|功能不可用|
|> 0|功能对应的值|

#### setFeature

```JS
    boolean setFeature(string key, number value)
```

**支持版本: (core 版本 >= 1.3.2)**

__*参数*__

- string key：功能的 key，合法值见下图

- number value: 值取决于功能的 key ，合法值见 `key 的合法值`

__key 的合法值__

|值|说明|最低版本|
|:--|:--|:--|
|"canvas.context2d.premultiply_image_data"| context 2d 是否将画布上的 data 做预乘处理，</br> `value` == 1 需要预乘，`value` == 0 不需要预乘|1.3.2|

__*返回值*__

- boolean: 功能状态是否设置成功