# MethodSwitcherManual&lt;TDelegate&gt; 类 #

方法调用的切换器，对于使用同一个基类的不同子类作为参数的多个方法，可以根据关键参数的实际类型调用相应的方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.MethodSwitcherManual](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1)<[TDelegate](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1)>

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class MethodSwitcherManual<TDelegate>

**类型参数**

TDelegate : 使用基类调用方法的委托。

**MethodSwitcherManual&lt;TDelegate&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[MethodSwitcherManual&lt;TDelegate&gt;(int, Delegate[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1..ctor)
&nbsp; 
使用指定的关键参数索引和方法委托列表初始化 [MethodSwitcherManual&lt;TDelegate&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Invoke](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1.Invoke)
&nbsp; 
获取调用方法的委托。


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
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 备注 ##

与 [MethodSwitcher](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher) 不同，[MethodSwitcherManual&lt;TDelegate&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1) 需要手动添加方法委托。关于方法切换器的更多信息，可以参加我的博文[《C# 方法调用的切换器》](http://www.cnblogs.com/cyjb/archive/p/MethodSwitcher.html)

## 示例 ##

下面演示了方法切换器的简单用法。

	class Program {
		static void A(int m) { Console.WriteLine("int"); }
		static void B(string m) { Console.WriteLine("string"); }
		static void C(Array m) { Console.WriteLine("Array"); }
		static void D(int[] m) { Console.WriteLine("int[]"); }
		static void E(object m) { Console.WriteLine("object"); }
		static void Main(string[] args) {
			MethodSwitcherManual<Action<object>> switcher =
				new MethodSwitcherManual<Action<object>>(0, (Action<int>)A,
				(Action<string>)B, (Action<Array>)C, (Action<int[]>)D, (Action<object>)E);
			switcher.Invoke(10);
			switcher.Invoke("10");
			switcher.Invoke(new int[0]);
			switcher.Invoke(new string[0]);
			switcher.Invoke(10L);
			return;
		}
	}



## 请参见 ##

**参考**

 - [MethodSwitcher 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**其它资源**

 - [《C# 方法调用的切换器》](http://www.cnblogs.com/cyjb/archive/p/MethodSwitcher.html)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
