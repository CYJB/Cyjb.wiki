# PowerBinder.ReorderArgumentArray 方法 #

从 [BindToMethod](https://github.com/CYJB/Cyjb/wiki/Cyjb.PowerBinder.BindToMethod) 返回后，将 *args* 参数还原为从 [BindToMethod](https://github.com/CYJB/Cyjb/wiki/Cyjb.PowerBinder.BindToMethod) 传入时的状态。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void ReorderArgumentArray (
		ref object[] args,
		object state
	)


**参数**

*args*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)[]  
&nbsp;&nbsp;传入的实参。参数的类型和值都可更改。

*state*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;联编程序提供的对象，用于跟踪参数的重新排序。

## 请参见 ##

**参考**

 - [PowerBinder 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.PowerBinder)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
