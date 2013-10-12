# BitList.AddRange 方法 (IEnumerable&lt;uint&gt;) #

将指定集合的元素添加到 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的末尾。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void AddRange (
		IEnumerable<uint> collection
	)


**参数**

*collection*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[UInt32](http://msdn2.microsoft.com/zh-CN/library/ctys3981)>  
&nbsp;&nbsp;一个集合，其元素应被添加到 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的末尾，其中每个整数表示 32 个连续位。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*collection* 为 ``null``。

## 请参见 ##

**参考**

 - [AddRange 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.AddRange)
 - [BitList 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
