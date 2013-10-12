# ConfigurationElementCollection&lt;TElement&gt;.IList.Insert 方法 #

在 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中的指定索引处插入项。

**命名空间：** [Cyjb.Configurations](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void IList.Insert (
		int index,
		object value
	)


**参数**

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;应插入 *value* 的位置的零始索引。

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;要插入 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中的对象。

**实现**

[IList.Insert(int, object)](http://msdn2.microsoft.com/zh-CN/library/zkf4388a)

## 异常 ##

 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 不是 [ConfigurationElementCollection&lt;TElement&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1) 中的有效索引。

## 请参见 ##

**参考**

 - [ConfigurationElementCollection&lt;TElement&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations.ConfigurationElementCollection`1)
 - [Cyjb.Configurations 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Configurations)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
