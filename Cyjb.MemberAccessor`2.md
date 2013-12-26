# MemberAccessor&lt;TTarget, TValue&gt; 类 #

表示实例属性或字段的存取器。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.MemberAccessor](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2)<[TTarget](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2)>

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class MemberAccessor<TTarget, TValue>

**类型参数**

TTarget : 包含实例属性或字段的对象的类型。

TValue : 实例属性或字段值的类型。

**MemberAccessor&lt;TTarget, TValue&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(Func&lt;TTarget, TValue&gt;, Action&lt;TTarget, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_Func{TTarget,TValue},Action{TTarget,TValue})
&nbsp; 
使用指定的访问委托，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_String)
&nbsp; 
使用实例属性或字段的名称，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示 *TTarget* 中的的实例属性或字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(string, Func&lt;TTarget, TValue&gt;, Action&lt;TTarget, TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_String,Func{TTarget,TValue},Action{TTarget,TValue})
&nbsp; 
使用指定的名字和访问委托，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(string, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_String,Boolean)
&nbsp; 
使用实例属性或字段的名称，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示 *TTarget* 中的的实例属性或字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(FieldInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_FieldInfo)
&nbsp; 
使用指定的字段，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(PropertyInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_PropertyInfo)
&nbsp; 
使用指定的实例属性，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例属性。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(PropertyInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_PropertyInfo,Boolean)
&nbsp; 
使用指定的实例属性，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例属性。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(Type, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_Type,String)
&nbsp; 
使用包含实例属性或字段的类型和名称，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例属性或字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;TTarget, TValue&gt;(Type, string, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor_Type,String,Boolean)
&nbsp; 
使用包含实例属性或字段的类型和名称，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例属性或字段。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Name](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2.Name)
&nbsp; 
获取实例属性或字段的名称。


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

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2.GetValue)
&nbsp; 
获取指定对象的实例属性或字段的值。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SetValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2.SetValue)
&nbsp; 
设置指定对象的实例属性或字段的值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
