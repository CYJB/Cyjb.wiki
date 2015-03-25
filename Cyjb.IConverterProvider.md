# IConverterProvider 接口 #

类型转换器的提供者，可以根据输入输出类型生成类型转换器。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public interface IConverterProvider

**IConverterProvider** 接口公开以下成员。

## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[OriginType](https://github.com/CYJB/Cyjb/wiki/Cyjb.IConverterProvider.OriginType)
&nbsp; 
获取类型转换器的源类型，与该类型相关的类型转换会查找当前提供者。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetConverterFrom](https://github.com/CYJB/Cyjb/wiki/Cyjb.IConverterProvider.GetConverterFrom)
&nbsp; 
返回将对象从 *inputType* 类型转换为 [OriginType](https://github.com/CYJB/Cyjb/wiki/Cyjb.IConverterProvider.OriginType) 类型的类型转换器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetConverterTo](https://github.com/CYJB/Cyjb/wiki/Cyjb.IConverterProvider.GetConverterTo)
&nbsp; 
返回将对象从 [OriginType](https://github.com/CYJB/Cyjb/wiki/Cyjb.IConverterProvider.OriginType) 类型转换为 *outputType* 类型的类型转换器。


## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
