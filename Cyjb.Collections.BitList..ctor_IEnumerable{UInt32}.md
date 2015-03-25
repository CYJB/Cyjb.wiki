# BitList 构造函数 (IEnumerable&lt;uint&gt;) #

初始化 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含从指定集合复制的元素。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public BitList (
		IEnumerable<uint> collection
	)


**参数**

*collection*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[UInt32](http://msdn2.microsoft.com/zh-CN/library/ctys3981)>  
&nbsp;&nbsp;一个集合，其元素被复制到新列表中，其中每个整数表示 32 个连续位。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*collection* 为 ``null``。

## 请参见 ##

**参考**

 - [BitList 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor)
 - [BitList 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
