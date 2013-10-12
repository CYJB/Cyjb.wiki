# BitList.Capacity 属性 #

获取或设置 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 在不调整大小的情况下能够容纳的元素总数。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public int Capacity { get; set; }

**属性值**

类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
在需要调整大小之前 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 能够容纳的元素的数目。

## 异常 ##

 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
``Capacity``            设置为小于 [Count](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList.Count) 的值。

## 请参见 ##

**参考**

 - [BitList 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
