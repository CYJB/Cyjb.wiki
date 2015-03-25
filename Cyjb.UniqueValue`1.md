# UniqueValue&lt;TValue&gt; 类 #

用于需要获取唯一值的情况。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.UniqueValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1)<[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1)>

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public class UniqueValue<TValue>

**类型参数**

TValue : 唯一值的类型。

**UniqueValue&lt;TValue&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UniqueValue&lt;TValue&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1..ctor_)
&nbsp; 
初始化 [UniqueValue&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UniqueValue&lt;TValue&gt;(IEqualityComparer&lt;TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1..ctor_IEqualityComparer{TValue})
&nbsp; 
使用指定的比较器初始化 [UniqueValue&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UniqueValue&lt;TValue&gt;(TValue)](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1..ctor_TValue)
&nbsp; 
使用指定的初始值初始化 [UniqueValue&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UniqueValue&lt;TValue&gt;(TValue, IEqualityComparer&lt;TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1..ctor_TValue,IEqualityComparer{TValue})
&nbsp; 
使用指定的初始值和比较器初始化 [UniqueValue&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsAmbig](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1.IsAmbig)
&nbsp; 
获取被设置的值是否是冲突的。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsEmpty](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1.IsEmpty)
&nbsp; 
获取是否还未设置值。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsUnique](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1.IsUnique)
&nbsp; 
获取被设置的值是否是唯一的。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Value](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1.Value)
&nbsp; 
获取或设置唯一的值。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ValueOrDefault](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1.ValueOrDefault)
&nbsp; 
获取唯一的值。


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
[Reset](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1.Reset)
&nbsp; 
将值重置为未设置状态。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](https://github.com/CYJB/Cyjb/wiki/Cyjb.UniqueValue`1.ToString)
&nbsp; 
返回当前对象的字符串表示形式。
（重写 [Object.ToString()](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)）

## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
