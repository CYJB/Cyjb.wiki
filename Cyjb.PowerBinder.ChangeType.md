# PowerBinder.ChangeType 方法 #

将给定 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的类型更改为给定 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public object ChangeType (
		object value,
		Type type,
		CultureInfo culture
	)


**参数**

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;要更改为新 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的对象。

*type*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;*value* 将变成的新 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。

*culture*  
&nbsp;&nbsp;类型：[System.Globalization.CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7)  
&nbsp;&nbsp;一个 [CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7) 实例，用于控制数据类型的强制转换。

**返回值**  

&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;一个包含作为新类型的给定值的对象。

## 请参见 ##

**参考**

 - [PowerBinder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.PowerBinder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
