# TypeExt.UniqueOpenGenericIsAssignableFrom 方法 (Type, Type, Type) #

确定当前的开放泛型类型的实例是否可以从指定 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的实例唯一分配，并返回唯一相应的封闭泛型类型。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static bool UniqueOpenGenericIsAssignableFrom (
		this Type type,
		Type fromType,
		out Type closedType
	)


**参数**

*type*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要判断的开放泛型类型。

*fromType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要与当前类型进行比较的类型。

*closedType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;如果可以唯一分配到开放泛型类型，则返回相应的封闭泛型类型；否则返回 ``null``。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果当前的开放泛型类型可以从 *fromType* 的实例唯一分配，则为 ``true``；否则为 ``false``。

## 备注 ##


如果一个类将一个泛型接口实现了多次，则不满足唯一实现，会返回 ``false``。仅当实现了一次时，才会返回 ``true``，以及相应的封闭泛型类型。

关于判断是否可以分配到开放泛型类型的算法可以参考我的博客文章 [《C# 判断类型间能否隐式或强制类型转换，以及开放泛型类型转换》](http://www.cnblogs.com/cyjb/archive/p/TypeAssignableFrom.html)。


## 示例 ##

下面是 [UniqueOpenGenericIsAssignableFrom(Type, Type, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.TypeExt.UniqueOpenGenericIsAssignableFrom_Type,Type,Type) 方法的简单示例：

	Type type;
	Console.WriteLine(typeof(IEnumerable<>).UniqueOpenGenericIsAssignableFrom(
		typeof(List>int>), out type));
	Console.WriteLine(type);
	Console.WriteLine(typeof(IEnumerable<>).UniqueOpenGenericIsAssignableFrom(
		typeof(TestClass)));
	class TestClass : IEnumerable<int>, IEnumerable<long> { }
	// 示例输出：
	// True
	// System.Collections.Generic.IEnumerable`1[System.Int32]
	// False



## 请参见 ##

**参考**

 - [UniqueOpenGenericIsAssignableFrom 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.TypeExt.UniqueOpenGenericIsAssignableFrom)
 - [TypeExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.TypeExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**其它资源**

 - [《C# 判断类型间能否隐式或强制类型转换，以及开放泛型类型转换》](http://www.cnblogs.com/cyjb/archive/p/TypeAssignableFrom.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
