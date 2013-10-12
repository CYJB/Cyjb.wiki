# BitList.InsertRange 方法 (int, int, bool) #

将指定长度的值插入 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 的指定索引处。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void InsertRange (
		int index,
		int length,
		bool value
	)


**参数**

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;应在此处插入值的从零开始的索引。

*length*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要插入的值的长度。

*value*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;要插入的值。

## 异常 ##

 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 小于 ``0``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*length* 小于 ``0``。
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
