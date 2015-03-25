# MemberAccessor&lt;TTarget, TValue&gt; 构造函数 (FieldInfo) #

使用指定的字段，初始化 [MemberAccessor&lt;TTarget, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2) 类的新实例，表示指定的字段。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public MemberAccessor<TTarget, TValue> (
		FieldInfo field
	)


**参数**

*field*  
&nbsp;&nbsp;类型：[System.Reflection.FieldInfo](http://msdn2.microsoft.com/zh-CN/library/d8c2tewk)  
&nbsp;&nbsp;要访问的字段。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*field* 为 ``null``。

## 请参见 ##

**参考**

 - [MemberAccessor&lt;TTarget, TValue&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor)
 - [MemberAccessor&lt;TTarget, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
