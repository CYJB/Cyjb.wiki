# StringExt 类 #

提供 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 类的扩展方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.StringExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt)

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class StringExt

**StringExt** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Combine](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Combine)
&nbsp; 
使用指定字符串，替换原字符串中连续的满足指定条件的字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CombineWhiteSpace(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.CombineWhiteSpace_String)
&nbsp; 
合并字符串中的空白。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CombineWhiteSpace(string, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.CombineWhiteSpace_String,String)
&nbsp; 
合并字符串中的空白，并使用指定字符串替换空白字符串。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Escape(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Escape_String)
&nbsp; 
返回当前字符串的转义字符串。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Escape(string, ISet&lt;Char&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Escape_String,ISet{Char})
&nbsp; 
返回当前字符串的转义字符串。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EscapeUnicode](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.EscapeUnicode)
&nbsp; 
返回当前字符串的 Unicode 转义字符串。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsNullOrEmpty](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.IsNullOrEmpty)
&nbsp; 
判断指定的字符串是否是 ``null`` 或者 [Empty](http://msdn2.microsoft.com/zh-CN/library/74wsya52)。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsNullOrWhiteSpace](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.IsNullOrWhiteSpace)
&nbsp; 
判断指定的字符串是否是 ``null``、[Empty](http://msdn2.microsoft.com/zh-CN/library/74wsya52) 或者仅由空白字符组成。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Left](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Left)
&nbsp; 
返回一个字符串，其中包含从指定字符串左端开始的指定数量的字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Reverse](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Reverse)
&nbsp; 
返回指定字符串的字符顺序是相反的字符串。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Right](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Right)
&nbsp; 
返回一个字符串，其中包含从指定字符串右端开始的指定数量的字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Slice(string, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Slice_String,Int32)
&nbsp; 
从此实例检索子字符串。子字符串从指定的字符位置开始到字符串的结尾。如果 *startIndex* 小于 ``0``，那么表示从字符串结束位置向前计算的位置。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Slice(string, int, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Slice_String,Int32,Int32)
&nbsp; 
从此实例检索子字符串。子字符串从指定的字符位置开始，从指定的字符位置结束。如果 *startIndex* 或 *endIndex*小于 ``0``，那么表示从字符串结束位置向前计算的位置。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[SubstringEx(string, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.SubstringEx_String,Int32)
&nbsp; 
从此实例检索子字符串。如果 *startIndex* 小于 ``0``，那么表示从字符串结束位置向前计算的位置。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[SubstringEx(string, int, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.SubstringEx_String,Int32,Int32)
&nbsp; 
从此实例检索子字符串。子字符串从指定的字符位置开始且具有指定的长度。如果 *startIndex* 小于 ``0``，那么表示从字符串结束位置向前计算的位置。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Unescape(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Unescape_String)
&nbsp; 
将字符串中的转义字符转换为原始的字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Unescape(string, ISet&lt;Char&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.Unescape_String,ISet{Char})
&nbsp; 
将字符串中的转义字符转换为原始的字符。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[UnescapeUnicode](https://github.com/CYJB/Cyjb/wiki/Cyjb.StringExt.UnescapeUnicode)
&nbsp; 
将字符串中的 \u,\U 和 \x 转义转换为对应的字符。


## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
