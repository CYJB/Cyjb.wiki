# IsHex(string, int) 方法 #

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
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;一个字符串。  

*index*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;要计算的字符在 *str* 中的位置。  

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果 *str* 中位于 *index* 处的字符是十进制数字，则为 ``true``；否则，为 ``false``。  
