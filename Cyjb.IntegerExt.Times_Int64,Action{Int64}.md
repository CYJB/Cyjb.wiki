# IntegerExt.Times 方法 (long, Action&lt;long&gt;) #

将指定操作执行多次。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static void Times (
		this long source,
		Action<long> action
	)


**参数**

*source*  
&nbsp;&nbsp;类型：[System.Int64](http://msdn2.microsoft.com/zh-CN/library/6yy583ek)  
&nbsp;&nbsp;要执行操作的次数。只有大于``0``时才有效。

*action*  
&nbsp;&nbsp;类型：[System.Action](http://msdn2.microsoft.com/zh-CN/library/018hxwa8)<[Int64](http://msdn2.microsoft.com/zh-CN/library/6yy583ek)>  
&nbsp;&nbsp;要执行的操作，参数为当前执行的次数。

## 请参见 ##

**参考**

 - [Times 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt.Times)
 - [IntegerExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
