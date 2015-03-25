# MemberAccessor&lt;T&gt; 构造函数 (string, Func&lt;T&gt;, Action&lt;T&gt;) #

使用指定的名字和访问委托，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public MemberAccessor<T> (
		string name,
		Func<T> getDelegate,
		Action<T> setDelegate
	)


**参数**

*name*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;属性或字段的名字。

*getDelegate*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb534960)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1)>  
&nbsp;&nbsp;用于获取属性或字段的委托。

*setDelegate*  
&nbsp;&nbsp;类型：[System.Action](http://msdn2.microsoft.com/zh-CN/library/018hxwa8)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1)>  
&nbsp;&nbsp;用于设置属性或字段的委托。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*name* 为 ``null`` 或空字符串。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*getDelegate* 和 *setDelegate* 全部为 ``null``。

## 请参见 ##

**参考**

 - [MemberAccessor&lt;T&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor)
 - [MemberAccessor&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
