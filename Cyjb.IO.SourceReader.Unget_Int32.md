# Unget(int) 方法 #

回退 *count* 个字符，只有之前的数据未被丢弃时才可以进行回退。Unget(1) 相当于 Unget()，但效率不如 Unget()。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public int Unget (
		int count
	)


**参数**

*count*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;要回退的字符个数。  

**返回值**

&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;实际回退的字符个数，小于等于 *count*。  
