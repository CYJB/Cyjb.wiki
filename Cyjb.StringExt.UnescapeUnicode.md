# StringExt.UnescapeUnicode 方法 #

将字符串中的 \u,\U 和 \x 转义转换为对应的字符。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string UnescapeUnicode (
		this string str
	)


**参数**

*str*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要转换的字符串。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;转换后的字符串。

## 备注 ##


解码方法支持 \x，\u 和 \U 转义，其中 \x 后面是 2 个十六进制字符，\u 后面是 4 个十六进制字符，\U 后面则是 8 个十六进制字符。使用 \U 转义时，大于 0x10FFFF 的值不被支持，会被舍弃。

如果不满足上面的情况，则不会进行转义，也不会报错。


## 请参见 ##

**参考**

 - [StringExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
