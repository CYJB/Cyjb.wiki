# CharExt.IsHex 方法 (string, int) #

指示指定字符串中位于指定位置处的字符是否属于十六进制数字类别。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static bool IsHex (
		string str,
		int index
	)


**参数**

*str*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;一个字符串。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要计算的字符在 *str* 中的位置。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果 *str* 中位于 *index* 处的字符是十进制数字，则为 ``true``；否则，为 ``false``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*str* 为 ``null``。
 - [IndexOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/77c5xay2)
 : 
*index* 大于等于字符串的长度或小于零。

## 请参见 ##

**参考**

 - [IsHex 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.CharExt.IsHex)
 - [CharExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.CharExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
