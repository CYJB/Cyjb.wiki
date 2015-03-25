# ISourceLocatable 接口 #

表示可在源文件中定位的对象。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public interface ISourceLocatable

**ISourceLocatable** 接口公开以下成员。

## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[End](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable.End)
&nbsp; 
获取在源文件中的结束位置。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable.Start)
&nbsp; 
获取在源文件中的起始位置。


## 备注 ##


表示从 [Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable.Start) 开始，到 [End](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable.End) （包含）结束的范围，要求 [Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable.Start) 属性的值小于等于 [End](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable.End) 属性的值。

若 [Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable.Start) 属性和 [End](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable.End) 属性的值都为 [Unknown](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourcePosition.Unknown)，则表示未知的位置。


## 请参见 ##

**参考**

 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
