# PowerBinder 类 #

从候选者列表中选择一个成员，并执行实参类型到形参类型的类型转换。在选择时，支持对泛型方法进行选择，并允许进行强制类型转换。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.Reflection.Binder](http://msdn2.microsoft.com/zh-CN/library/y135dh1e)
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Reflection.PowerBinder](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder)

**命名空间：** [Cyjb.Reflection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public sealed class PowerBinder : Binder

**PowerBinder** 类公开以下成员。

## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Default](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.Default)
&nbsp; 
获取默认的 [PowerBinder](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder) 实例。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Explicit](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.Explicit)
&nbsp; 
获取可以进行显式类型转换的 [PowerBinder](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder) 实例。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BindToField](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.BindToField)
&nbsp; 
基于指定的判据，从给定的字段集中选择一个字段。
（重写 [Binder.BindToField(BindingFlags, FieldInfo[], object, CultureInfo)](http://msdn2.microsoft.com/zh-CN/library/f24fw4d2)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BindToMethod](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.BindToMethod)
&nbsp; 
基于提供的参数，从给定的方法集中选择要调用的方法。
（重写 [Binder.BindToMethod(BindingFlags, MethodBase[], object[], ParameterModifier[], CultureInfo, string[], object)](http://msdn2.microsoft.com/zh-CN/library/499cczax)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ChangeType](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.ChangeType)
&nbsp; 
将给定 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的类型更改为给定 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（重写 [Binder.ChangeType(object, Type, CultureInfo)](http://msdn2.microsoft.com/zh-CN/library/32xk4wk0)）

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
[ReorderArgumentArray](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.ReorderArgumentArray)
&nbsp; 
从 [BindToMethod](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.BindToMethod) 返回后，将 *args* 参数还原为从 [BindToMethod](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.BindToMethod) 传入时的状态。
（重写 [Binder.ReorderArgumentArray(object[], object)](http://msdn2.microsoft.com/zh-CN/library/fkfk4w88)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SelectMethod](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.SelectMethod)
&nbsp; 
基于参数类型，从给定的方法集中选择一个方法。允许通过指定 [OptionalParamBinding](http://msdn2.microsoft.com/zh-CN/library/bb494381) 来匹配可选参数。
（重写 [Binder.SelectMethod(BindingFlags, MethodBase[], Type[], ParameterModifier[])](http://msdn2.microsoft.com/zh-CN/library/d2k5cyzy)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[SelectProperty](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder.SelectProperty)
&nbsp; 
基于参数类型，从给定的属性集中选择一个属性。
（重写 [Binder.SelectProperty(BindingFlags, PropertyInfo[], Type, Type[], ParameterModifier[])](http://msdn2.microsoft.com/zh-CN/library/2txbe58d)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前对象的字符串。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 备注 ##


[PowerBinder](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder) 类是对 [Binder](http://msdn2.microsoft.com/zh-CN/library/y135dh1e) 类的扩展，支持泛型方法和强制类型转换，可以有效的扩展反射得到类型成员的过程。

关于 [Binder](http://msdn2.microsoft.com/zh-CN/library/y135dh1e) 类的原理，以及 [PowerBinder](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder) 类的实现，可以参见我的博文[《C# 使用 Binder 类自定义反射》](http://www.cnblogs.com/cyjb/archive/p/PowerBinder.html)。

关于进行泛型类型推断的原理，可以参考我的博文[《C# 泛型方法的类型推断》](http://www.cnblogs.com/cyjb/archive/p/GenericArgumentsInferences.html)。


## 示例 ##

下面的例子演示了 [PowerBinder](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.PowerBinder) 对泛型方法和强制类型转换的支持。

	class TestClass {
		public static void TestMethod(int value) { }
		public static void TestMethod2<T>(T value) { }
	}
	Type outputType = typeof(TestClass);
	Console.WriteLine(outputType.GetMethod("TestMethod", new Type[] { typeof(long) }));
	Console.WriteLine(outputType.GetMethod("TestMethod", BindingFlags.Static | BindingFlags.Public,
		PowerBinder.CastBinder, new Type[] { typeof(long) }, null));
	Console.WriteLine(outputType.GetMethod("TestMethod2", new Type[] { typeof(string) }));
	Console.WriteLine(outputType.GetMethod("TestMethod2", BindingFlags.Static | BindingFlags.Public,
		PowerBinder.DefaultBinder, new Type[] { typeof(string) }, null));



## 请参见 ##

**参考**

 - [Cyjb.Reflection 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)

**其它资源**

 - [《C# 泛型方法的类型推断》](http://www.cnblogs.com/cyjb/archive/p/GenericArgumentsInferences.html)
 - [《C# 使用 Binder 类自定义反射》](http://www.cnblogs.com/cyjb/archive/p/PowerBinder.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
