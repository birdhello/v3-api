## 文件

### getFileSystemManager

```JS
    FileSystemManager getFileSystemManager()
```

获取全局唯一的文件管理器

__*返回值*__

- FileSystemManager: 文件管理器

### FileSystemManager.access

```JS
    FileSystemManager.access(Object object)
```

判断文件/目录是否存在

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|path|string|是|要判断是否存在的文件/目录路径|
|success|function|否|文件存在的回调函数|
|fail|function|否|文件不存在的回调函数|
|complete|function|否|接口调用结束的回调函数|

__*fail 回调函数的参数*__

- Object res: 返回错误信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|errMsg|string|错误信息|

__errMsg 的合法值说明__

|错误信息|说明|
|:--|:--|
|fail no such file or directory|文件/目录不存在|

### FileSystemManager.accessSync

```JS
    FileSystemManager.accessSync(string path)
```

**支持版本: (core 版本 >= 1.1.0)**

判断文件/目录是否存在

是 `FileSystemManager.access` 的同步版本

__*参数*__

- string path: 要判断是否存在的文件/目录路径

__*捕获异常的参数*__

- string error: 返回错误信息，合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|fail no such file or directory|文件/目录不存在|

### FileSystemManager.appendFile

```JS
    FileSystemManager.appendFile(Object object)
```

**支持版本: (core 版本 >= 1.1.0)**

在文件结尾追加内容

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|默认值|是否必填|说明|
|:--|:--|:--|:--|:--|
|filePath|string||是|要追加内容的文件路径|
|data|string||是|要追加的文本或二进制数据|
|encoding|string|utf8|否|指定写入文件的字符编码，合法值见下图|
|success|function||否|接口调用成功的回调函数|
|fail|function||否|接口调用失败的回调函数|
|complete|function||否|接口调用结束的回调函数|

__*encoding 合法值说明*__

|值|说明|
|:--|:--|
|utf8|utf-8 字符编码|
|utf-8|utf-8 字符编码|
|binary|二进制|

### FileSystemManager.appendFileSync

```JS
    FileSystemManager.appendFileSync(
        string filePath,
        string | ArrayBuffer data,
        string encoding)
```

**支持版本: (core 版本 >= 1.1.0)**

在文件结尾追加内容

是 `FileSystemManager.appendFile` 的同步版本

__*参数*__

- string filePath: 要追加内容的文件路径

- string|ArrayBuffer data: 要追加的文本或二进制数据

- string encoding: 指定写入文件的字符编码，合法值见下图

__*encoding 合法值说明*__

|值|说明|
|:--|:--|
|utf8|utf-8 编码|
|utf-8|utf-8 编码|
|binary|二进制|

__*捕获异常的参数*__

- string error: 返回错误信息，合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|指定的 filePath 文件不存在，或是一个目录|
|permission denied|指定目标文件路径没有写权限|

### FileSystemManager.copyFile

```JS
    FileSystemManager.copyFile(Object object)
```

复制文件

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|srcPath|string|是|源文件路径，只可以是普通文件|
|destPath|string|是|目标文件路径|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

### FileSystemManager.copyFileSync

```JS
    FileSystemManager.copyFileSync(string srcPath, string destPath)
```

拷贝文件

`FileSystemManager.copyFile` 的同步版本

__*参数*__

- string srcPath: 源文件路径，只可以是普通文件

- string destPath: 目标文件路径

__*捕获异常的参数*__

- string error: 返回错误信息，具体合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|源文件不存在，或目标文件路径的上层目录不存在|
|permission denied|指定目标文件路径没有写权限|

### FileSystemManager.getFileInfo

```JS
    FileSystemManager.getFileInfo(Object object)
```

获取本地临时文件或本地用户文件的文件信息

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|filePath|string|是|要读取的文件路径|
|success|function|否|接口调用成功的回调函数。具体属性说明见下表|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回文件信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|size|number|文件大小，以字节为单位|

### FileSystemManager.mkdir

```JS
    FileSystemManager.mkdir(Object object)
```

创建目录

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|最低版本|
|:--|:--|:--|:--|:--|
|dirPath|string|是|创建的目录路径|
|recursive|boolean|否|是否在递归创建该目录的上级目录后再创建该目录。<br/>如果对应的上级目录已经存在，则不创建该上级目录。<br/>如 dirPath 为 a/b/c/d 且 recursive 为 true，<br/>将创建 a 目录，再在 a 目录下创建 b 目录，<br/>以此类推直至创建 a/b/c 目录下的 d 目录|1.1.0|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

### FileSystemManager.mkdirSync

```JS
    FileSystemManager.mkdirSync(string dirPath, boolean recursive)
```

**支持版本: (core 版本 >= 1.1.0)**

创建目录

`FileSystemManager.mkdir` 的同步版本

__*参数*__

- string dirPath: 创建的目录路径

- boolean recursive: 是否在递归创建该目录的上级目录后再创建该目录。如果对应的上级目录已经存在，则不创建该上级目录。如 dirPath 为 a/b/c/d 且 recursive 为 true，将创建 a 目录，再在 a 目录下创建 b 目录，以此类推直至创建 a/b/c 目录下的 d 目录

__*捕获异常的参数*__

- error: 返回错误信息，合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|上级目录不存在|
|permission denied|指定目标文件路径没有写权限|
|file already exists|有同名文件或目录|

### FileSystemManager.readdir

```JS
    FileSystemManager.readdir(Object object)
```

读取目录内文件列表

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|dirPath|string|是|要读取的目录路径|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回指定目录的信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|files|Array.&lt;string&gt;|指定目录下的文件名数组|

### FileSystemManager.readdirSync

```JS
    FileSystemManager.readdirSync(string dirPath)
```

**支持版本: (core 版本 >= 1.1.0)**

读取目录

是 `FileSystemManager.readdir` 的同步版本

__*参数*__

- string dirPath: 要删除的目录路径

__*返回值*__

- Array files: 指定目录下的文件名数组

__*捕获异常的参数*__

- string error: 返回错误信息，具体合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|目录不存在|
|directory not empty|目录不为空|

### FileSystemManager.readFile

```JS
    FileSystemManager.readFile(Object object)
```

读取本地文件内容

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|默认值|是否必填|说明|最低版本|
|:--|:--|:--|:--|:--|:--|
|filePath|string||是|要读取的文件的路径||
|encoding|string|binary|否|指定读取文件的字符编码，合法值见下图||
|position|number||否|从文件指定位置开始读，如果不指定，<br/>则从文件头开始读。读取的范围应该<br/>是左闭右开区间 [position, position+length)。<br/>有效范围：[0, fileLength - 1]。单位：byte|2.0.0|
|length|number|否||指定文件的长度，如果不指定，则读到文件末尾。<br/>有效范围：[1, fileLength]。单位：byte|2.0.0|
|success|function||否|接口调用成功的回调函数||
|fail|function|否||接口调用失败的回调函数||
|complete||function|否|接口调用结束的回调函数||

__encoding 合法值说明__

|值|说明|最低版本|
|:--|:--|:--|
|utf8|utf-8 编码||
|utf-8|utf-8 编码|1.3.2|
|binary|二进制||

__*success 回调函数的参数*__

- Object res: 返回文件信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|data|string/ArrayBuffer|文件内容|

### FileSystemManager.readFileSync

```JS
    FileSystemManager.readFileSync(
        string filePath,
        string encoding,
        string position,
        string length)
```

**支持版本: (core 版本 >= 1.1.0)**

读取文件

`FileSystemManager.readFile` 的同步版本

__*参数*__

|属性|键值类型|说明|最低版本|
|:--|:--|:--|:--|
|filePath|string|要读取的文件的路径||
|encoding|string|指定读取文件的字符编码，合法值见下图||
|position|number|从文件指定位置开始读，如果不指定，<br/>则从文件头开始读。读取的范围应该<br/>是左闭右开区间 [position, position+length)。<br/>有效范围：[0, fileLength - 1]。单位：byte|2.0.0|
|length|number|指定文件的长度，如果不指定，则读到文件末尾。<br/>有效范围：[1, fileLength]。单位：byte|2.0.0|

__encoding 合法值说明__

|值|说明|最低版本|
|:--|:--|:--|
|utf8|utf-8 编码||
|utf-8|utf-8 编码|1.3.2|
|binary|二进制||

__*返回值*__

- string|ArrayBuffer data: 文件内容

__*捕获异常的参数*__

- string error: 返回错误信息，合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|指定的 `filePath` 所在目录不存在|

### FileSystemManager.rename

```JS
    FileSystemManager.rename(Object object)
```

重命名文件

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|oldPath|string|是|源文件路径，可以是普通文件或目录|
|newPath|string|是|新文件路径|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

### FileSystemManager.renameSync

```JS
    FileSystemManager.renameSync(string oldPath, string newPath)
```

**支持版本: (core 版本 >= 1.1.0)**

重命名文件

`FileSystemManager.rename` 的同步版本

__*参数*__

- string oldPath: 源文件路径，可以是普通文件或目录

- string newPath: 新文件路径

__*捕获异常的参数*__

- string error: 返回错误信息，合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|源文件不存在，或目标文件路径的上层目录不存在|
|permission denied|没有写权限|

### FileSystemManager.rmdir

```JS
    FileSystemManager.rmdir(Object object)
```

删除目录

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|最低版本|
|:--|:--|:--|:--|:--|
|dirPath|Object|是|要删除的目录路径||
|recursive|boolean|false|是否递归删除目录。如果为 true，则删除该目录和该目录下的所有子目录以及文件|1.1.0|
|success|function|否|接口调用成功的回调函数||
|fail|function|否|接口调用失败的回调函数||
|complete|function|否|接口调用结束的回调函数||

### FileSystemManager.rmdirSync

```JS
    FileSystemManager.rmdirSync(string dirPath, boolean recursive)
```

**支持版本: (core 版本 >= 1.1.0)**

移除目录

`FileSystemManager.rmdir` 的同步版本

__*参数*__

- string dirPath: 要删除的目录路径

- string newPath: 是否递归删除目录。如果为 true，则删除该目录和该目录下的所有子目录以及文件

__*捕获异常的参数*__

- string error: 返回错误信息，具体合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|目录不存在|
|directory not empty|目录不为空|

### FileSystemManager.saveFile

```JS
    FileSystemManager.saveFile(Object object)
```

保存临时文件到本地

此接口会移动临时文件，因此调用成功后，`tempFilePath` 将不可用

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|tempFilePath|string|是|临时存储文件路径|
|filePath|string|是|要存储的文件路径|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数，指定目录不存在调用|
|complete|function|否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回存储文件后的信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|savedFilePath|string|存储后的文件路径|

### FileSystemManager.saveFileSync

```JS
    string FileSystemManager.saveFileSync(
        string tempFilePath,
        string filePath)
```

**支持版本: (core 版本 >= 1.1.0)**

保存临时文件到本地

是 `FileSystemManager.saveFile` 的同步版本

__*参数*__

- string tempFilePath: 临时存储文件路径

- string filePath: 要存储的文件路径

__*返回值*__

- string savedFilePath: 存储后的文件路径

__*捕获异常的参数*__

- string error: 返回错误信息，具体合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|指定的 tempFilePath 文件不存在，或是一个目录|
|permission denied|指定目标文件路径没有写权限|

### FileSystemManager.stat

```JS
    Stats FileSystemManager.stat(Object object)
```

获取文件 `Stats` 对象

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|默认值|是否必填|说明|最低版本|
|:--|:--|:--|:--|:--|:--|
|path|string||是|文件/目录路径|
|recursive|bool|false|否|是否递归获取目录下的每个文件的 Stats 信息|1.1.0|
|success|function||否|接口调用成功的回调函数|
|fail|function||否|接口调用失败的回调函数|
|complete|function||否|接口调用结束的回调函数|

__*success 回调函数的参数*__

- Object res: 返回文件的信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|errMsg|string|错误信息，具体的说明见下图|
|stats|Stats/Object|当 recursive 为 false 时，res.stats 是一个 Stats 对象，具体的说明见下图。<br/>当 recursive 为 true 且 path 是一个目录的路径时，res.stats 是一个 Object，<br/>key 以 path 为根路径的相对路径，value 是该路径对应的 Stats 对象|

__errMsg 的合法值说明__

|值|说明|
|:--|:--|
|stat:ok|接口调用成功|

__*Stats 的属性说明*__

|属性|键值类型|说明|
|:--|:--|:--|
|mode|string|文件的类型和存取的权限，对应 POSIX stat.st_mode|
|size|number |文件大小，单位：B|
|lastAccessedTime|number|文件最近一次被存取或被执行的时间，UNIX 时间戳|
|lastModifiedTime|number|文件最后一次被修改的时间，UNIX 时间戳|

__*fail 回调函数的参数*__

- Object res: 返回错误信息

__res 的属性说明__

|属性|键值类型|说明|
|:--|:--|:--|
|errMsg|string|错误信息|

__errMsg 的合法值说明__

|值|说明|
|:--|:--|
|fail permission denied|没有读权限|
|fail no such file or directory|文件不存在|

### FileSystemManager.statSync

```JS
    Stats | Object FileSystemManager.statSync(
        string path,
        boolean recursive)
```

**支持版本: (core 版本 >= 1.1.0)**

获取文件 `Stats` 对象

`FileSystemManager.stat` 的同步版本

__*参数*__

- string path: 要删除的目录路径

- boolean recursive: 是否递归获取目录中所有文件的信息

__*返回值*__

- Stats: 当 `recursive` 为 false 时，返回是一个 `Stats` 对象，具体说明见下图

- Object: 当 `recursive` 为 true 且 path 是一个目录的路径时，返回是一个 Object，key 以 path 为根路径的相对路径，value 是该路径对应的 Stats 对象

__*Stats 的属性说明*__

|属性|键值类型|说明|
|:--|:--|:--|
|mode|string|文件的类型和存取的权限，对应 POSIX stat.st_mode|
|size|number |文件大小，单位：B|
|lastAccessedTime|number |文件最近一次被存取或被执行的时间，UNIX 时间戳|
|lastModifiedTime|number |文件最后一次被修改的时间，UNIX 时间戳|

__*捕获异常的参数*__

- error: 返回错误信息，具体合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|文件不存在|

### FileSystemManager.unlink

```JS
    FileSystemManager.unlink(Object object)
```

删除文件

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|filePath|string|是|要删除的文件路径|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

### FileSystemManager.unlinkSync

```JS
    FileSystemManager.unlinkSync(string path)
```

**支持版本: (core 版本 >= 1.1.0)**

删除文件

`FileSystemManager.unlink` 的同步版本

__*参数*__

- string filePath: 要删除的文件路径

__*捕获异常的参数*__

- string error: 返回错误信息，具体合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|文件不存在|

### FileSystemManager.unzip

```JS
    FileSystemManager.unzip(Object object)
```

解压文件

__*参数*__

- Object object: 传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|是否必填|说明|
|:--|:--|:--|:--|
|zipFilePath|string|是|源文件路径，只可以是 zip 压缩文件|
|targetPath|string|是|目标目录路径|
|success|function|否|接口调用成功的回调函数|
|fail|function|否|接口调用失败的回调函数|
|complete|function|否|接口调用结束的回调函数|

### FileSystemManager.writeFile

```JS
    FileSystemManager.writeFile(Object object)
```

写文件

__*参数*__

- Object object:  传入参数，具体的属性见下表

__object 的属性说明__

|属性|键值类型|默认值|是否必填|说明|
|:--|:--|:--|:--|:--|
|filePath|string||是|要写入的文件路径|
|data|string/ArrayBuffer||是|要写入的文本或二进制数据|
|encoding|string|utf8|否|指定写入文件的字符编码，具体的合法值见下图|
|success|function||否|接口调用成功的回调函数|
|fail|function||否|接口调用失败的回调函数，指定目录不存在调用|
|complete|function||否|接口调用结束的回调函数|

__*encoding 合法值说明*__

|值|说明|
|:--|:--|
|utf8|utf-8 字符编码|
|utf-8|utf-8 字符编码|
|binary|二进制|

### FileSystemManager.writeFileSync

```JS
    FileSystemManager.writeFileSync(
        string filePath,
        string | ArrayBuffer data,
        string encoding)
```

**支持版本: (core 版本 >= 1.1.0)**

写文件

`FileSystemManager.writeFile` 的同步版本

__*参数*__

- string filePath: 要追加内容的文件路径

- string|ArrayBuffer data: 要追加的文本或二进制数据

- string encoding: 指定写入文件的字符编码，具体的合法值见下图

__*encoding 合法值说明*__

|值|说明|
|:--|:--|
|utf8|utf-8 字符编码|
|utf-8|utf-8 字符编码|
|binary|二进制|

__*捕获异常的参数*__

- string error: 返回错误信息，具体合法值见下图

__error 的合法值说明__

|错误信息|说明|
|:--|:--|
|no such file or directory|指定的 filePath 文件不存在，或是一个目录|
|permission denied|指定目标文件路径没有写权限|

### Stats.isDirectory

```JS
    boolean Stats.isDirectory()
```

判断当前文件是否一个目录

__*返回值*__

- boolean: 表示当前文件是否一个目录

### Stats.isFile

```JS
    boolean Stats.isFile()
```

判断当前文件是否一个普通文件

__*返回值*__

- boolean: 表示当前文件是否一个普通文件
