# SourceReader 类 #

表示支持行列计数的源文件读取器。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.IO.SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader)

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class SourceReader : IDisposable

**SourceReader** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceReader(TextReader)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader..ctor_TextReader)
&nbsp; 
使用指定的字符读取器初始化 [SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceReader(TextReader, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader..ctor_TextReader,Int32)
&nbsp; 
使用指定的字符读取器和 Tab 宽度初始化 [SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceReader(TextReader, SourcePosition)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader..ctor_TextReader,SourcePosition)
&nbsp; 
使用指定的字符读取器和起始位置初始化 [SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceReader(TextReader, SourcePosition, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader..ctor_TextReader,SourcePosition,Int32)
&nbsp; 
使用指定的字符读取器、起始位置和 Tab 宽度初始化 [SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[BaseReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.BaseReader)
&nbsp; 
获取基础的字符读取器。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[BeforeStartPosition](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.BeforeStartPosition)
&nbsp; 
获取起始索引之前的源代码位置（不包括被丢弃的字符）。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Index](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Index)
&nbsp; 
获取或设置当前的字符索引。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[PlaceHolders](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.PlaceHolders)
&nbsp; 
获取字符的占位符队列，可以修改特定索引字符所占的长度。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[StartPosition](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.StartPosition)
&nbsp; 
获取或设置起始索引的源代码位置（不包括被丢弃的字符）。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Accept](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Accept)
&nbsp; 
将当前位置之前的数据全部丢弃，并返回被丢弃的数据。之后的 [Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_) 操作至多回退到当前位置。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AcceptToken&lt;T&gt;(T)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.AcceptToken_T)
&nbsp; 
将当前位置之前的数据全部丢弃，并以 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 的形式返回被丢弃的数据。之后的 [Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_) 操作至多回退到当前位置。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AcceptToken&lt;T&gt;(T, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.AcceptToken_T,Object)
&nbsp; 
将当前位置之前的数据全部丢弃，并以 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 的形式返回被丢弃的数据。之后的 [Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_) 操作至多回退到当前位置。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Close](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Close)
&nbsp; 
关闭 [SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 对象和基础字符读取器，并释放与读取器关联的所有系统资源。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Dispose](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Dispose)
&nbsp; 
执行与释放或重置非托管资源相关的应用程序定义的任务。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Drop](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Drop)
&nbsp; 
将当前位置之前的数据全部丢弃，之后的 [Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_) 操作至多回退到当前位置。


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
允许对象在“垃圾回收”回收之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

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
[Peek](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Peek_)
&nbsp; 
返回下一个可用的字符，但不使用它。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Peek(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Peek_Int32)
&nbsp; 
返回文本读取器中之后的 *idx* 索引的字符，但不使用它。Peek(0) 就相当于 Peek()，但效率不如 Peek()。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Read](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Read_)
&nbsp; 
读取文本读取器中的下一个字符并使该字符的位置提升一个字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Read(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Read_Int32)
&nbsp; 
读取文本读取器中之后的 *idx* 索引的字符，并使该字符的位置提升。``Read(0)`` 与 [Read](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Read_) 等价。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ReadedBlock](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.ReadedBlock)
&nbsp; 
返回当前位置之前的数据。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_)
&nbsp; 
回退最后被读取的字符，只有之前的数据未被丢弃时才可以进行回退。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Unget(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_Int32)
&nbsp; 
回退 *count* 个字符，只有之前的数据未被丢弃时才可以进行回退。``Unget(1)`` 与 [Unget](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader.Unget_) 等价。


## 备注 ##

[SourceReader](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceReader) 类中，包含一个环形字符缓冲区，关于环形字符缓冲区的详细解释，请参见我的 C# 词法分析器系列博文[《C# 词法分析器（二）输入缓冲和代码定位》](http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html)。

## 请参见 ##

**参考**

 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**其它资源**

 - [《C# 词法分析器（二）输入缓冲和代码定位》](http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
