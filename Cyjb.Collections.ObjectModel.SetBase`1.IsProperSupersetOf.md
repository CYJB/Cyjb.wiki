# SetBase&lt;T&gt;.IsProperSupersetOf 方法 #

确定当前集合是否为指定集合的真超集合。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool IsProperSupersetOf (
		IEnumerable<T> other
	)


**参数**

*other*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)>  
&nbsp;&nbsp;要与当前集合进行比较的集合。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果当前集合是 *other* 的真超集合，则为 ``true``；否则为 ``false``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*other* 为 ``null``。

## 请参见 ##

**参考**

 - [SetBase&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
