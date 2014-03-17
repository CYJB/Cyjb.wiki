# DoubleComparer 类 #

表示双精度浮点数的比较器。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.Collections.Generic.Comparer](http://msdn2.microsoft.com/zh-CN/library/cfttsh47)<[Double](http://msdn2.microsoft.com/zh-CN/library/643eft0t)>
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.DoubleComparer](https://github.com/CYJB/Cyjb/wiki/Cyjb.DoubleComparer)

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class DoubleComparer : Comparer<double>, IComparer, 
		IComparer<double>

**DoubleComparer** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DoubleComparer(double)](https://github.com/CYJB/Cyjb/wiki/Cyjb.DoubleComparer..ctor)
&nbsp; 
使用比较时要使用的精度，初始化 [DoubleComparer](https://github.com/CYJB/Cyjb/wiki/Cyjb.DoubleComparer) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Default](https://github.com/CYJB/Cyjb/wiki/Cyjb.DoubleComparer.Default)
&nbsp; 
获取默认的双精度浮点数比较器。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Compare](https://github.com/CYJB/Cyjb/wiki/Cyjb.DoubleComparer.Compare)
&nbsp; 
比较两个双精度浮点数并返回一个值，指示一个双精度浮点数是小于、等于还是大于另一个双精度浮点数。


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
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 字段 ##

![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[DefaultEpsilon](https://github.com/CYJB/Cyjb/wiki/Cyjb.DoubleComparer.DefaultEpsilon)
&nbsp; 
比较时使用的默认精度。


## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IComparer.Compare](http://msdn2.microsoft.com/zh-CN/library/bb346115)
&nbsp; 
比较两个对象并返回一个值，指示一个对象是小于、等于还是大于另一个对象。
（继承自 [Comparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/cfttsh47)）

## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
