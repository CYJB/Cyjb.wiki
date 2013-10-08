# LruCache&lt;TKey, TValue&gt; 类 #

表示使用改进的最近最少使用算法的对象缓冲池。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;[Cyjb.Utility.LruCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2)

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class LruCache<TKey, TValue> : ICache<TKey, TValue>, IDisposable

**类型参数**

TKey : 缓冲对象的键的类型。

TValue : 缓冲对象的类型。

**LruCache&lt;TKey, TValue&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[LruCache&lt;TKey, TValue&gt;(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2..ctor_Int32)
&nbsp; 
使用指定的最大对象数目初始化 
[LruCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[LruCache&lt;TKey, TValue&gt;(int, double)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2..ctor_Int32,Double)
&nbsp; 
使用指定的最大对象数目和热对象所占的百分比初始化 
[LruCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.Count)
&nbsp; 
获取实际包含在缓存中的对象数目。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[MaxSize](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.MaxSize)
&nbsp; 
获取缓存中可以保存的最大对象数目。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[LruCache&lt;TKey, TValue&gt;(int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2..ctor_Int32)
&nbsp; 
使用指定的最大对象数目初始化 
[LruCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[LruCache&lt;TKey, TValue&gt;(int, double)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2..ctor_Int32,Double)
&nbsp; 
使用指定的最大对象数目和热对象所占的百分比初始化 
[LruCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.Add)
&nbsp; 
将指定的键和对象添加到缓存中，无论键是否存在。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.Clear)
&nbsp; 
清空缓存中的所有对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.Contains)
&nbsp; 
确定缓存中是否包含指定的键。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Dispose](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.Dispose)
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
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetOrAdd](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.GetOrAdd)
&nbsp; 
从缓存中获取与指定的键关联的对象，如果不存在则将对象添加到缓存中。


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
[Remove](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.Remove)
&nbsp; 
从缓存中移除并返回具有指定键的对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ToString**
&nbsp; 
返回表示当前 
**Object** 的 
**String**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TryGet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2.TryGet)
&nbsp; 
尝试从缓存中获取与指定的键关联的对象。


## 请参见 ##

 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
