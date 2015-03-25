# MemberAccessor&lt;TTarget, TValue&gt; 构造函数 (Type, string, bool) #

使用包含实例属性或字段的类型和名称，初始化 [MemberAccessor&lt;TTarget, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2) 类的新实例，表示指定的实例属性或字段。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public MemberAccessor<TTarget, TValue> (
		Type targetType,
		string name,
		bool nonPublic
	)


**参数**

*targetType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;包含实例属性或字段的类型。

*name*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;实例属性或字段的名称。

*nonPublic*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;指示是否应访问非公共实例属性或字段。如果要访问非公共实例属性或字段，则为 ``true``；否则为 ``false``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*targetType* 为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*name* 为 ``null`` 或空字符串。

## 请参见 ##

**参考**

 - [MemberAccessor&lt;TTarget, TValue&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2..ctor)
 - [MemberAccessor&lt;TTarget, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.MemberAccessor`2)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
