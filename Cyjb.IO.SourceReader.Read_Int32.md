# Read(int) 方法 #

读取文本读取器中之后的 *idx* 索引的字符，并使该字符的位置提升。Read(0) 就相当于 Read()，但效率不如 Read()。

**命名空间：** [Cyjb.IO](https://github.com/CYJB/Cyjb/wiki/Cyjb.IO)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public int Read (
		int idx
	)


**参数**

*idx*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;  

**返回值**

&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;文本读取器中之后的 *idx* 索引的字符，或为 ``-1``（如果没有更多的可用字符）。  
