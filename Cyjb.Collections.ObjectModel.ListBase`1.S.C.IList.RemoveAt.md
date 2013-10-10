# ListBase&lt;T&gt;.IList.RemoveAt 方法  #

移除指定索引处的 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 项。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void IList.RemoveAt (
		int index
	)


**参数**

*index*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;从零开始的索引（属于要移除的项）。

**实现**

**IList.RemoveAt(int) 方法**

## 异常 ##

 - **ArgumentOutOfRangeException**
 : 
*index* 不是 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 中的有效索引。
 - **NotSupportedException**
 : 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 是只读的。

## 请参见 ##

**参考**

 - [Cyjb.Collections.ObjectModel.ListBase&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
