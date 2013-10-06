# Next(int, int) 方法 #

返回一个指定范围内的随机数。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static int Next (
		int minValue,
		int maxValue
	)


**参数**

*minValue*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;返回的随机数的下界（随机数可取该下界值）。  

*maxValue*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;返回的随机数的上界（随机数不能取该上界值）。*maxValue* 必须大于或等于 *minValue*。  

**返回值**

&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;一个大于等于 *minValue* 且小于 *maxValue* 的 ``32`` 位带符号整数，即：返回的值范围包括 *minValue* 但不包括 *maxValue*。如果 *minValue* 等于 *maxValue*，则返回 *minValue*。  
