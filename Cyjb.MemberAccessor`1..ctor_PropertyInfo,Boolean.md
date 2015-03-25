# MemberAccessor&lt;T&gt; 构造函数 (PropertyInfo, bool) #

使用指定的静态属性，初始化 [MemberAccessor&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1) 类的新实例，表示指定的静态属性。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public MemberAccessor<T> (
		PropertyInfo property,
		bool nonPublic
	)


**参数**

*property*  
&nbsp;&nbsp;类型：[System.Reflection.PropertyInfo](http://msdn2.microsoft.com/zh-CN/library/8z852kf5)  
&nbsp;&nbsp;要访问的静态属性。

*nonPublic*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;指示是否应访问非公共属性。如果要访问非公共属性，则为 ``true``；否则为 ``false``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*property* 为 ``null``。

## 请参见 ##

**参考**

 - [MemberAccessor&lt;T&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1..ctor)
 - [MemberAccessor&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`1)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
