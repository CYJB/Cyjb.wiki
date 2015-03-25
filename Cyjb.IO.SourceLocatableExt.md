# SourceLocatableExt 类 #

提供可在源文件中定位的对象的扩展方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.IO.SourceLocatableExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt)

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class SourceLocatableExt

**SourceLocatableExt** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Contains(ISourceLocatable, ISourceLocatable)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt.Contains_ISourceLocatable,ISourceLocatable)
&nbsp; 
返回指定的 [ISourceLocatable](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable) 是否完全包含在当前范围中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Contains(ISourceLocatable, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt.Contains_ISourceLocatable,Int32)
&nbsp; 
返回指定的索引是否完全包含在当前范围中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Contains(ISourceLocatable, int, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt.Contains_ISourceLocatable,Int32,Int32)
&nbsp; 
返回指定的行列位置是否完全包含在当前范围中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Contains(ISourceLocatable, SourcePosition)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt.Contains_ISourceLocatable,SourcePosition)
&nbsp; 
返回指定的位置是否完全包含在当前范围中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsUnknown](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt.IsUnknown)
&nbsp; 
获取指定对象是否表示未知范围。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Length](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt.Length)
&nbsp; 
获取指定对象在源文件中的字符长度。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Overlap](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt.Overlap)
&nbsp; 
返回当前范围与指定 [ISourceLocatable](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable) 的重叠范围，如果不存在则为 [Unknown](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceRange.Unknown)。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[OverlapsWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocatableExt.OverlapsWith)
&nbsp; 
返回指定的 [ISourceLocatable](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable) 是否与当前范围存在重叠。


## 请参见 ##

**参考**

 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
