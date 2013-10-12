# CharSet.IsProperSupersetOf 方法 #

确定当前集是否为指定集合的真（严格）超集。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool IsProperSupersetOf (
		IEnumerable<Char> other
	)


**参数**

*other*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s)>  
&nbsp;&nbsp;要与当前集进行比较的集合。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果当前集是 *other* 的真超集，则为 ``true``；否则为 ``false``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*other* 为 ``null``。

## 请参见 ##

**参考**

 - [CharSet 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
