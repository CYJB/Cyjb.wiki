# TypeExt.IsImplicitFrom 方法  #

确定当前的 
**Type** 的实例是否可以从指定 
**Type** 的实例进行隐式类型转换。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static bool IsImplicitFrom (
		Type type,
		Type fromType
	)


**参数**

*type*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要判断的实例。

*fromType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;要与当前类型进行比较的类型。

**返回值**

&nbsp;&nbsp;类型：**System.Boolean**  
&nbsp;&nbsp;如果当前 
**Type** 可以从 
*fromType*            的实例分配或进行隐式类型转换，则为 
``true``；否则为 
``false``。

## 请参见 ##

 - [Cyjb.TypeExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.TypeExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
