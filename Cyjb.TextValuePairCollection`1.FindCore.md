# TextValuePairCollection&lt;TValue&gt;.FindCore 方法 #

使用指定值搜索具有指定属性说明符的项的索引。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected int FindCore (
		PropertyDescriptor prop,
		object key
	)


**参数**

*prop*  
&nbsp;&nbsp;类型：[System.ComponentModel.PropertyDescriptor](http://msdn2.microsoft.com/zh-CN/library/3cfx2yfs)  
&nbsp;&nbsp;要搜索的 [PropertyDescriptor](http://msdn2.microsoft.com/zh-CN/library/3cfx2yfs)。

*key*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;要匹配的 *prop* 值。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;与属性说明符匹配并包含指定值的项的从零开始的索引。

## 请参见 ##

**参考**

 - [TextValuePairCollection&lt;TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
