# Cocos Runtime JavaScript API 说明

Cocos Runtime 从 V2 开始，不再提供本来在 V1 版本中提供的一部分 DOM 和 BOM 适配函数，如果游戏需要依赖那些适配函数，请在游戏包根目录的 `game.config.json` 配置文件中指定`runtimeVersion` 的值为 `2.0.0` 以下的版本或不设置此值；此时 V2 版本的 Cocos Runtime 将以兼容 V1 的模式运行，提供 V1 版本的 JavaScript API。

当 `runtimeVersion` 的值为 `2.0.0` 或以上版本时，Cocos Runtime 给 JavaScript 运行环境提供的 V2 版本的 API 的相关说明请参阅本文档；如果值为 `2.0.0` 以下版本或不设置时，请参考 V1 版本的 Cocos Runtime JavaScript API 说明文档。

如无特殊说明，文档中所示 API 都通过调用全局函数 `loadRuntime()` 得到 runtime 对象来进行访问。

