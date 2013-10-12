# TypeExt.IsImplicitFrom 方法 #

确定当前的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的实例是否可以从指定 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的实例进行隐式类型转换。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static bool IsImplicitFrom (
		this Type type,
		Type fromType
	)


**参数**

*type*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要判断的实例。

*fromType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;要与当前类型进行比较的类型。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 可以从 *fromType*            的实例分配或进行隐式类型转换，则为 ``true``；否则为 ``false``。

## 备注 ##

判断类型间能否进行隐式类型转换的算法来自于 《CSharp Language Specification》v5.0 的第 6.1 节，更多信息可以参考我的博客文章 [《C# 判断类型间能否隐式或强制类型转换，以及开放泛型类型转换》](http://www.cnblogs.com/cyjb/archive/p/TypeAssignableFrom.html)。

## 示例 ##

下面是 [IsImplicitFrom](https://github.com/CYJB/Cyjb/wiki/Cyjb.TypeExt.IsImplicitFrom) 方法与 [IsAssignableFrom](http://msdn2.microsoft.com/zh-CN/library/twa2x35x) 方法的一些对比。

	Console.WriteLine(typeof(object).IsAssignableFrom(typeof(uint))); // True
	Console.WriteLine(typeof(object).IsImplicitFrom(typeof(uint))); // True
	Console.WriteLine(typeof(int).IsAssignableFrom(typeof(short))); // False
	Console.WriteLine(typeof(int).IsImplicitFrom(typeof(short))); // True
	Console.WriteLine(typeof(long?).IsAssignableFrom(typeof(int?))); // False
	Console.WriteLine(typeof(long?).IsImplicitFrom(typeof(int?))); // True
	Console.WriteLine(typeof(long).IsAssignableFrom(typeof(TestClass))); // False
	Console.WriteLine(typeof(long).IsImplicitFrom(typeof(TestClass))); // True
	class TestClass {
	    public static implicit operator int(TestClass t) { return 1; }
	}



## 请参见 ##

**参考**

 - [TypeExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.TypeExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**其它资源**

 - [《C# 判断类型间能否隐式或强制类型转换，以及开放泛型类型转换》](http://www.cnblogs.com/cyjb/archive/p/TypeAssignableFrom.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
