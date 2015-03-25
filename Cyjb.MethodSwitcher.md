# MethodSwitcher 类 #

方法调用的切换器，对于使用同一个基类的不同子类作为参数的多个方法，能够自动推断关键参数（使用不同子类的参数，必须是唯一的），并根据关键参数的实际类型调用相应的方法。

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
[Create&lt;TDelegate&gt;(object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.Create_Object)
&nbsp; 
创建指定对象中与默认指定相关的实例方法切换器，会自动推断关键参数（使用不同子类的参数，必须是唯一的）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Create&lt;TDelegate&gt;(object, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.Create_Object,String)
&nbsp; 
创建指定对象中与标识指定相关的实例方法切换器，会自动推断关键参数（使用不同子类的参数，必须是唯一的）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Create&lt;TDelegate&gt;(Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.Create_Type)
&nbsp; 
创建指定类型中与默认标识相关的静态方法切换器，会自动推断关键参数（使用不同子类的参数，必须是唯一的）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Create&lt;TDelegate&gt;(Type, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.Create_Type,String)
&nbsp; 
创建指定类型中与标识指定相关的静态方法切换器，会自动推断关键参数（使用不同子类的参数，必须是唯一的）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Create&lt;TDelegate&gt;(Delegate[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.Create_Delegate[])
&nbsp; 
创建与指定委托列表相关的方法切换器，会自动推断关键参数（使用不同子类的参数，必须是唯一的）。


## 备注 ##

[MethodSwitcher](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher) 可以手动添加委托，也可以自动从类型中寻找处理器。关于方法切换器的更多信息，可以参加我的博文[《C# 方法调用的切换器》](http://www.cnblogs.com/cyjb/archive/p/MethodSwitcher.html)

## 示例 ##

下面演示了手动添加委托的简单用法。

	class Program {
		static void A(int m) { Console.WriteLine("int"); }
		static void B(string m) { Console.WriteLine("string"); }
		static void C(Array m) { Console.WriteLine("Array"); }
		static void D(int[] m) { Console.WriteLine("int[]"); }
		static void E(object m) { Console.WriteLine("object"); }
		static void Main(string[] args) {
			Action<object> invoke = MethodSwitcher.Create<Action<object>>((Action<int>)A,
				(Action<string>)B, (Action<Array>)C, (Action<int[]>)D, (Action<object>)E);
			invoke(10);
			invoke("10");
			invoke(new int[0]);
			invoke(new string[0]);
			invoke(10L);
		}
	}



## 请参见 ##

**参考**

 - [ProcessorAttribute 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ProcessorAttribute)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**其它资源**

 - [《C# 方法调用的切换器》](http://www.cnblogs.com/cyjb/archive/p/MethodSwitcher.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
