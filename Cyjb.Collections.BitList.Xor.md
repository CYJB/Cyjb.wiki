# BitList.Xor 方法 #

对当前 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的元素和指定的 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的相应元素执行按位“异或”运算。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public BitList Xor (
		BitList value
	)


**参数**

*value*  
&nbsp;&nbsp;类型：[Cyjb.Collections.BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)  
&nbsp;&nbsp;要对其执行按位“异或”运算的 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Collections.BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)  
&nbsp;&nbsp;当前实例，包含对当前 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的元素和指定的 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的相应元素执行按位“异或”运算的结果。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*value*            为 ``null``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*value*            和当前 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的元素数不同。

## 请参见 ##

**参考**

 - [BitList 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
