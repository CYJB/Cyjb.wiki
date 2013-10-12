# MethodSwitcher 类 #

方法调用的切换器，对于使用同一个基类的不同子类作为参数的多个方法，可以根据关键参数的实际类型调用相应的方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.MethodSwitcher](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher)

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class MethodSwitcher

**MethodSwitcher** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetSwitcher&lt;TDelegate&gt;(object, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.GetSwitcher_Object,Int32)
&nbsp; 
返回指定对象中与默认标识符相关的实例方法切换器。多次获取特定类型中同一标识符的方法切换器，必须使用相同的 *TDelegate* 和 *index*。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetSwitcher&lt;TDelegate&gt;(object, int, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.GetSwitcher_Object,Int32,String)
&nbsp; 
返回指定对象中与指定标识符相关的实例方法切换器。多次获取特定类型中同一标识符的方法切换器，必须使用相同的 *TDelegate* 和 *index*。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetSwitcher&lt;TDelegate&gt;(Type, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.GetSwitcher_Type,Int32)
&nbsp; 
返回 *type* 中与默认标识符相关的静态方法切换器。多次获取特定类型中同一标识符的方法切换器，必须使用相同的 *TDelegate* 和 *index*。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetSwitcher&lt;TDelegate&gt;(Type, int, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.GetSwitcher_Type,Int32,String)
&nbsp; 
返回 *type* 中与指定标识符相关的静态方法切换器。多次获取特定类型中同一标识符的方法切换器，必须使用相同的 *TDelegate* 和 *index*。


## 备注 ##

[MethodSwitcher](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher) 可以自动从类型中寻找方法处理器，无需手动配置。关于方法切换器的更多信息，可以参加我的博文[《C# 方法调用的切换器》](http://www.cnblogs.com/cyjb/archive/p/MethodSwitcher.html)

## 示例 ##

下面演示了方法切换器的简单用法。

	class Program {
		[Processor]
		static void A(int m) { Console.WriteLine("int"); }
		[Processor]
		static void B(string m) { Console.WriteLine("string"); }
		[Processor]
		static void C(Array m) { Console.WriteLine("Array"); }
		[Processor]
		static void D(int[] m) { Console.WriteLine("int[]"); }
		[Processor]
		static void E(object m) { Console.WriteLine("object"); }
		static void Main(string[] args) {
			Action<object> invoke = MethodSwitcher.GetSwitcher<Action<object>>(typeof(Program), 0);
			invoke(10);
			invoke("10");
			invoke(new int[0]);
			invoke(new string[0]);
			invoke(10L);
			return;
		}
	}



## 请参见 ##

**参考**

 - [MethodSwitcherManual&lt;TDelegate&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1)
 - [ProcessorAttribute 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ProcessorAttribute)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**其它资源**

 - [《C# 方法调用的切换器》](http://www.cnblogs.com/cyjb/archive/p/MethodSwitcher.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
