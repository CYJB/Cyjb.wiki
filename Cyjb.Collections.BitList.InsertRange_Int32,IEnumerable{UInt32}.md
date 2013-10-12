# BitList.InsertRange 方法 (int, IEnumerable&lt;uint&gt;) #

将指定集合中的元素插入 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void InsertRange (
		int index,
		IEnumerable<uint> collection
	)


**参数**

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;应在此处插入新元素的从零开始的索引。

*collection*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[UInt32](http://msdn2.microsoft.com/zh-CN/library/ctys3981)>  
&nbsp;&nbsp;一个集合，应将其元素插入到 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中，其中每个整数表示 32 个连续位。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*collection* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 小于 ``0``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 大于 [Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.Count)。

## 请参见 ##

**参考**

 - [InsertRange 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.InsertRange)
 - [BitList 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
