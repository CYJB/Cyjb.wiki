# SourceLocation 结构 #

表示源文件中的位置信息。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public struct SourceLocation : IEquatable<SourceLocation>, 
		IComparable<SourceLocation>

**SourceLocation** 结构公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SourceLocation(int, int, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation..ctor)
&nbsp; 
使用索引、行和列初始化 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation) 结构的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Col](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.Col)
&nbsp; 
获取所在的列。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Index](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.Index)
&nbsp; 
获取索引。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Line](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.Line)
&nbsp; 
获取所在的行。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CompareTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.CompareTo)
&nbsp; 
比较当前对象和同一类型的另一对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)。
（重写 [ValueType.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/2dts52z7)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(SourceLocation)](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.Equals_SourceLocation)
&nbsp; 
指示当前对象是否等于同一类型的另一个对象。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.GetHashCode)
&nbsp; 
用于 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation) 类型的哈希函数。
（重写 [ValueType.GetHashCode()](http://msdn2.microsoft.com/zh-CN/library/y3509fc2)）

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
[ToString](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.ToString)
&nbsp; 
返回当前对象的字符串表示形式。
（重写 [ValueType.ToString()](http://msdn2.microsoft.com/zh-CN/library/wb77sz3h)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.op_Equality)
&nbsp; 
判断两个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GreaterThan](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.op_GreaterThan)
&nbsp; 
判断第一个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation) 是否大于第二个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GreaterThanOrEqual](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.op_GreaterThanOrEqual)
&nbsp; 
判断第一个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation) 是否大于等于第二个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.op_Inequality)
&nbsp; 
判断两个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation) 是否不同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[LessThan](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.op_LessThan)
&nbsp; 
判断第一个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation) 是否小于第二个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[LessThanOrEqual](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.op_LessThanOrEqual)
&nbsp; 
判断第一个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation) 是否小于等于第二个 [SourceLocation](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation)。


## 字段 ##

![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Invalid](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO.SourceLocation.Invalid)
&nbsp; 
表示无效的位置信息。


## 请参见 ##

**参考**

 - [Cyjb.IO 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
