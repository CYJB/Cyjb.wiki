# MethodSwitcher.GetSwitcher&lt;TDelegate&gt; 方法 (object, int, string) #

返回指定对象中与指定标识符相关的实例方法切换器。多次获取特定类型中同一标识符的方法切换器，必须使用相同的 *TDelegate* 和 *index*。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TDelegate GetSwitcher<TDelegate> (
		object target,
		int index,
		string id
	)


**类型参数**

TDelegate : 使用基类型调用方法的委托。

**参数**

*target*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;实例方法的目标对象。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;方法的关键参数索引。

*id*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;方法切换器的标识符。

**返回值**  

&nbsp;&nbsp;类型：[TDelegate](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.GetSwitcher_Object,Int32,String)  
&nbsp;&nbsp;指定对象中与指定标识符相关的实例方法切换器。

## 请参见 ##

**参考**

 - [GetSwitcher 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher.GetSwitcher)
 - [MethodSwitcher 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MethodSwitcher)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
