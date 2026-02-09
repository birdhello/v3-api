## 数据缓存

### localStorage

支持标准的 Web Local Storage 功能，请查看 [Local Storage API 参考文档](https://developer.mozilla.org/en-US/docs/Web/API/Storage/LocalStorage)。在此基础上，
扩展了 `localStorage` 的属性，具体说明见下面

#### localStorage.currentSize

```js
    localStorage.currentSize
```

当前占用的字符个数

#### localStorage.limitSize

```js
    localStorage.limitSize
```

存储字符的最大数量，默认 `10MB`

__*注意*__

- `localStorage` 并不能写入10个大小为 `1MB` 个字符的数据，因为数据 key 和也要占用一部分字符个数，所以最多只能写入9个 `1MB` 个字符的数据，写入第10个时会因超出存储字符的最大数量而失败

