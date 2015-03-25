# ReadOnlySet&lt;T&gt; 构造函数 (IEnumerable&lt;T&gt;) #

将 [ReadOnlySet&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1) 类的新实例初始化为指定集合的包装。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public ReadOnlySet<T> (
		IEnumerable<T> set
	)


**参数**

*set*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1)>  
&nbsp;&nbsp;由新的集合包装的集合。

## 备注 ##

如果 *set* 实现了 [ISet&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/dd412081)接口，则使用 *set* 作为内部集合；否则使用  作为内部集合。

## 请参见 ##

**参考**

 - [ReadOnlySet&lt;T&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1..ctor)
 - [ReadOnlySet&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlySet`1)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
