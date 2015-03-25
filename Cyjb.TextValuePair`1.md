# TextValuePair&lt;TValue&gt; 类 #

表示泛型的文本-值对。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.TextValuePair](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1)<[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1)>

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public sealed class TextValuePair<TValue> : IEditableObject, 
		INotifyPropertyChanged, INotifyPropertyChanging, 
		IEquatable<TextValuePair<TValue>>

**类型参数**

TValue : 值的数据类型。

**TextValuePair&lt;TValue&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TextValuePair&lt;TValue&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1..ctor_)
&nbsp; 
初始化 [TextValuePair&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TextValuePair&lt;TValue&gt;(string, TValue)](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1..ctor_String,TValue)
&nbsp; 
使用指定的文本和值初始化 [TextValuePair&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.Text)
&nbsp; 
获取或设置文本。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Value](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.Value)
&nbsp; 
获取或设置文本对应的值。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(TextValuePair&lt;TValue&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.Equals_TextValuePair{TValue})
&nbsp; 
指示当前对象是否等于同一类型的另一个对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [TextValuePair&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1)。
（重写 [Object.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许对象在“垃圾回收”回收之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.GetHashCode)
&nbsp; 
用于 [TextValuePair&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1) 类型的哈希函数。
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
&nbsp; 
[ToString](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.ToString)
&nbsp; 
使用文本和值的字符串表示形式返回 [TextValuePair&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1) 的字符串表示形式。
（重写 [Object.ToString()](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.op_Equality)
&nbsp; 
判断两个 [TextValuePair&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Explicit](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.op_Explicit)
&nbsp; 
从 [TextValuePair](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair) 类型的显式类型转换。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Implicit](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.op_Implicit)
&nbsp; 
到 [TextValuePair](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair) 类型的隐式类型转换。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.op_Inequality)
&nbsp; 
判断两个 [TextValuePair&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1) 是否不同。


## 事件 ##

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[PropertyChanged](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.PropertyChanged)
&nbsp; 
当属性更改后发生。


![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[PropertyChanging](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.PropertyChanging)
&nbsp; 
当属性值将要更改时发生。


## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEditableObject.BeginEdit](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.S.C.IEditableObject.BeginEdit)
&nbsp; 
开始编辑对象。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEditableObject.CancelEdit](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.S.C.IEditableObject.CancelEdit)
&nbsp; 
放弃上一次 [BeginEdit](http://msdn2.microsoft.com/zh-CN/library/hyb0dw6b) 调用之后的更改。


![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEditableObject.EndEdit](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1.S.C.IEditableObject.EndEdit)
&nbsp; 
将上一次 [BeginEdit](http://msdn2.microsoft.com/zh-CN/library/hyb0dw6b) 或[AddNew](http://msdn2.microsoft.com/zh-CN/library/6td34t05) 调用之后所进行的更改推到基础对象中。


## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
