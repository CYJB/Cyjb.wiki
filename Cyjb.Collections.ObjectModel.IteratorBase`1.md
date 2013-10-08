# IteratorBase&lt;T&gt; 类 #

为迭代器提供基类。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;[Cyjb.Collections.ObjectModel.IteratorBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1)

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public abstract class IteratorBase<T> : IEnumerator<T>, IDisposable, IEnumerator, 
		IEnumerable<T>, IEnumerable

**类型参数**

T : 迭代的元素类型。

**IteratorBase&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[IteratorBase&lt;T&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1..ctor)
&nbsp; 
初始化 
[IteratorBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Current](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.Current)
&nbsp; 
获取集合中位于枚举数当前位置的元素。


## 方法 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[IteratorBase&lt;T&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1..ctor)
&nbsp; 
初始化 
[IteratorBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1) 类的新实例。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Clone](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.Clone)
&nbsp; 
创建一个与当前迭代器相同的示例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Dispose](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.Dispose_)
&nbsp; 
执行与释放或重置非托管资源相关的应用程序定义的任务。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Dispose(bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.Dispose_Boolean)
&nbsp; 
执行与释放或重置非托管资源相关的应用程序定义的任务。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
确定指定的 
**Object** 是否等于当前的 
**Object**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Finalize**
&nbsp; 
允许 
**Object** 在“垃圾回收”回收 
**Object** 之前尝试释放资源并执行其他清理操作。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 
**Type**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 
**Object** 的浅表副本。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MoveNext](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.MoveNext)
&nbsp; 
将枚举数推进到集合的下一个元素。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MoveNextInternal](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.MoveNextInternal)
&nbsp; 
将枚举数推进到集合的下一个元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Reset](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.Reset)
&nbsp; 
将枚举数设置为其初始位置，该位置位于集合中第一个元素之前。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ToString**
&nbsp; 
返回表示当前 
**Object** 的 
**String**。
（继承自 **Object**）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.S.C.IEnumerable.GetEnumerator)
&nbsp; 
返回一个循环访问集合的枚举器。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerator.Current](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.IteratorBase`1.S.C.IEnumerator.Current)
&nbsp; 
获取集合中的当前元素。


## 请参见 ##

 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
