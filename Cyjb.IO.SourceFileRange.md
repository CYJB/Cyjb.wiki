# SourceFileRange 类 #

表示指定源文件中的指定范围。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.IO.SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange)

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public class SourceFileRange : ISourceFileLocatable, ISourceLocatable, 
		IEquatable<SourceFileRange>, IComparable<SourceFileRange>

**SourceFileRange** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceFileRange(string, ISourceLocatable)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange..ctor_String,ISourceLocatable)
&nbsp; 
使用指定的源文件名称和范围初始化 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceFileRange(string, SourcePosition)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange..ctor_String,SourcePosition)
&nbsp; 
使用指定的源文件名称和位置初始化 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 类的新实例。结束位置与起始位置相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceFileRange(string, SourcePosition, SourcePosition)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange..ctor_String,SourcePosition,SourcePosition)
&nbsp; 
使用指定的源文件名称和范围初始化 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[End](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.End)
&nbsp; 
获取在源文件中的结束位置。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[FileName](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.FileName)
&nbsp; 
获取源文件的名称。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsUnknown](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.IsUnknown)
&nbsp; 
获取当前范围是否表示未知范围。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Length](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Length)
&nbsp; 
获取当前范围在源文件中的字符长度。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Start)
&nbsp; 
获取在源文件中的起始位置。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CompareTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.CompareTo)
&nbsp; 
比较当前对象和同一类型的另一对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains(ISourceLocatable)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Contains_ISourceLocatable)
&nbsp; 
返回指定的 [ISourceLocatable](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable) 是否完全包含在当前范围中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Contains_Int32)
&nbsp; 
返回指定的索引是否完全包含在当前范围中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains(int, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Contains_Int32,Int32)
&nbsp; 
返回指定的行列位置是否完全包含在当前范围中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains(SourcePosition)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Contains_SourcePosition)
&nbsp; 
返回指定的位置是否完全包含在当前范围中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange)。
（重写 [Object.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(SourceFileRange)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Equals_SourceFileRange)
&nbsp; 
指示当前对象是否等于同一类型的另一个对象。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许对象在“垃圾回收”回收之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.GetHashCode)
&nbsp; 
用于 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 类型的哈希函数。
（重写 [Object.GetHashCode()](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)）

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
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Merge(string, IEnumerable&lt;ISourceLocatable&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Merge_String,IEnumerable{ISourceLocatable})
&nbsp; 
返回将指定的一个或多个范围合并的结果，忽略无效范围。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Merge(string, ISourceLocatable[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Merge_String,ISourceLocatable[])
&nbsp; 
返回将指定的一个或多个范围合并的结果，忽略无效范围。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Overlap](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Overlap)
&nbsp; 
返回当前范围与指定 [ISourceLocatable](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable) 的重叠范围。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OverlapsWith](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.OverlapsWith)
&nbsp; 
返回指定的 [ISourceLocatable](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.ISourceLocatable) 是否与当前范围存在重叠。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.ToString)
&nbsp; 
返回当前对象的字符串表示形式。
（重写 [Object.ToString()](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.op_Equality)
&nbsp; 
判断两个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GreaterThan](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.op_GreaterThan)
&nbsp; 
判断第一个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 是否大于第二个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange)。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GreaterThanOrEqual](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.op_GreaterThanOrEqual)
&nbsp; 
判断第一个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 是否大于等于第二个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange)。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Implicit](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.op_Implicit)
&nbsp; 
到 [SourceRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceRange) 类的隐式类型转换。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.op_Inequality)
&nbsp; 
判断两个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 是否不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[LessThan](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.op_LessThan)
&nbsp; 
判断第一个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 是否小于第二个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange)。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[LessThanOrEqual](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.op_LessThanOrEqual)
&nbsp; 
判断第一个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange) 是否小于等于第二个 [SourceFileRange](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange)。


## 备注 ##


表示从 [Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Start) 开始，到 [End](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.End) （包含）结束的范围，要求 [Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Start) 属性的值小于等于 [End](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.End) 属性的值。

若 [Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.Start) 属性和 [End](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceFileRange.End) 属性的值都为 [Unknown](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourcePosition.Unknown)，则表示未知的位置。


## 请参见 ##

**参考**

 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
