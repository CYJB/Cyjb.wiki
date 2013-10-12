# SourceLocator 类 #

提供可以用于在源文件中定位的方法。支持 \n（Unix） 和 \r\n（Windows） 作为换行符。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.IO.SourceLocator](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator)

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class SourceLocator

**SourceLocator** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceLocator()](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator..ctor_)
&nbsp; 
使用默认的 Tab 宽度初始化 [SourceLocator](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceLocator(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator..ctor_Int32)
&nbsp; 
使用默认的 Tab 宽度初始化 [SourceLocator](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Location](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Location)
&nbsp; 
获取当前读进字符的的位置。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[NextLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.NextLocation)
&nbsp; 
获取下一个字符的位置。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[TabSize](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.TabSize)
&nbsp; 
获取 Tab 的宽度。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Forward(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Forward_String)
&nbsp; 
在源文件中前进一个字符串。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Forward(string, int, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Forward_String,Int32,Int32)
&nbsp; 
在源文件中前进一个字符串的一部分。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Forward(Char)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Forward_Char)
&nbsp; 
在源文件中前进一个字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Forward(Char[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Forward_Char[])
&nbsp; 
在源文件中前进一个字符数组。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Forward(Char[], int, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Forward_Char[],Int32,Int32)
&nbsp; 
在源文件中前进一个字符数组的一部分。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Reset](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.Reset)
&nbsp; 
重置当前的定位信息。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 字段 ##

![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[DefaultTabSize](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocator.DefaultTabSize)
&nbsp; 
默认的 Tab 长度。


## 备注 ##


对代码定位方法的详细解释，请参见我的 C# 词法分析器系列博文[《C# 词法分析器（二）输入缓冲和代码定位》](http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html#SourceLocation)。

在大量调用 [GetByteCount](http://msdn2.microsoft.com/zh-CN/library/z2s2h516) 方法（用于判断字符是全角还是半角）的时候，可能会导致多次垃圾回收，影响程序的效率。关于此问题的详细解释，请参见我的博文[《C# 中容易忽视的 Encoding.GetByteCount 内存问题》](http://www.cnblogs.com/cyjb/archive/p/GetByteCountMemoryProblem.html)。


## 请参见 ##

**参考**

 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**其它资源**

 - [《C# 词法分析器（二）输入缓冲和代码定位》](http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html#SourceLocation)
 - [《C# 中容易忽视的 Encoding.GetByteCount 内存问题》](http://www.cnblogs.com/cyjb/archive/p/GetByteCountMemoryProblem.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
