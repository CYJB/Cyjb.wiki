# MethodSwitcherManual&lt;TDelegate&gt; 构造函数 (int, Delegate[]) #

使用指定的关键参数索引和方法委托列表初始化 [MethodSwitcherManual&lt;TDelegate&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1) 类的新实例。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public MethodSwitcherManual<TDelegate> (
		int idx,
		Delegate[] methods
	)


**参数**

*idx*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;关键参数的索引。

*methods*  
&nbsp;&nbsp;类型：[System.Delegate](http://msdn2.microsoft.com/zh-CN/library/y22acf51)[]  
&nbsp;&nbsp;使用不同子类作为参数的方法列表。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*TDelegate* 不继承[MulticastDelegate](http://msdn2.microsoft.com/zh-CN/library/1kswf507)。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*idx* 小于零或者大于等于 *TDelegate* 的参数个数。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*methods* 中存在为 ``null`` 的方法。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*methods* 中存在不与 *TDelegate* 兼容的方法。

## 请参见 ##

**参考**

 - [MethodSwitcherManual&lt;TDelegate&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcherManual`1)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
