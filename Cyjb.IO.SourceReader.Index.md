# SourceReader.Index 属性 #

获取或设置当前的字符索引。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public int Index { get; set; }

**属性值**

类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
当前的字符索引，该索引从零开始。设置索引时，不能达到被丢弃的字符，或者超出文件结尾。

## 备注 ##

由于允许通过 [PlaceHolders](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.PlaceHolders) 属性更改字符所占用的范围，因此 [Index](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Index) 属性可能与 [StartPosition](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.StartPosition) 和 [BeforeStartPosition](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.BeforeStartPosition) 的 ``Index`` 属性不同。

## 请参见 ##

**参考**

 - [SourceReader 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)
 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
