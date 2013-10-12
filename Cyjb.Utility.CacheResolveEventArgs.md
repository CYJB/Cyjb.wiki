# CacheResolveEventArgs 类 #

为创建缓冲池事件提供数据。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.EventArgs](http://msdn2.microsoft.com/zh-CN/library/118wxtk3)
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Utility.CacheResolveEventArgs](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs)

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class CacheResolveEventArgs : EventArgs

**CacheResolveEventArgs** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CacheResolveEventArgs(string, Type, Type, ConfigurationErrorsException)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs..ctor)
&nbsp; 
使用缓冲池的键、缓冲对象的类型和已发生的 [ConfigurationErrorsException](http://msdn2.microsoft.com/zh-CN/library/ms134182) 初始化 [CacheResolveEventArgs](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CacheKeyType](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs.CacheKeyType)
&nbsp; 
缓冲对象的键的类型。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CacheObject](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs.CacheObject)
&nbsp; 
获取或设置新的缓冲池对象。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CacheValueType](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs.CacheValueType)
&nbsp; 
缓冲对象的类型。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Exception](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs.Exception)
&nbsp; 
获取创建缓冲池时已发生的 [ConfigurationErrorsException](http://msdn2.microsoft.com/zh-CN/library/ms134182)。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Key](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs.Key)
&nbsp; 
获取缓冲池的键。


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
[ToString](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs.ToString)
&nbsp; 
返回当前对象的字符串表示形式。
（重写 [Object.ToString()](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)）

## 请参见 ##

**参考**

 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
