# MemberAccessor&lt;T&gt; 类 #

表示属性或字段的存取器。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.MemberAccessor](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1)>

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class MemberAccessor<T>

**类型参数**

T : 属性或字段值的类型。

**MemberAccessor&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(Func&lt;T&gt;, Action&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_Func{T},Action{T})
&nbsp; 
使用指定的访问委托，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(object, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_Object,String)
&nbsp; 
使用包含属性或字段的对象和名称，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例属性或字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(object, string, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_Object,String,Boolean)
&nbsp; 
使用包含属性或字段的对象和名称，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例属性或字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(object, FieldInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_Object,FieldInfo)
&nbsp; 
使用包含属性的对象和字段信息，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(object, PropertyInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_Object,PropertyInfo)
&nbsp; 
使用包含属性的对象和属性信息，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例属性。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(object, PropertyInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_Object,PropertyInfo,Boolean)
&nbsp; 
使用包含属性的对象和属性信息，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的实例属性。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(string, Func&lt;T&gt;, Action&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_String,Func{T},Action{T})
&nbsp; 
使用指定的名字和访问委托，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(FieldInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_FieldInfo)
&nbsp; 
使用指定的静态字段，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的静态字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(PropertyInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_PropertyInfo)
&nbsp; 
使用指定的静态属性，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的静态属性。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(PropertyInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_PropertyInfo,Boolean)
&nbsp; 
使用指定的静态属性，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的静态属性。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(Type, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_Type,String)
&nbsp; 
使用包含静态属性或字段的类型和名称，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的静态属性或字段。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MemberAccessor&lt;T&gt;(Type, string, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor_Type,String,Boolean)
&nbsp; 
使用包含静态属性或字段的类型和名称，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的静态属性或字段。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Name](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1.Name)
&nbsp; 
获取属性或字段的名称。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Value](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1.Value)
&nbsp; 
获取或设置属性或字段的值。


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
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
