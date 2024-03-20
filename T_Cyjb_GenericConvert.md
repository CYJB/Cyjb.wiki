# GenericConvert 类
 

提供将一种类型转换为另一种类型的方法。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.GenericConvert<br />
**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static class GenericConvert
```

The GenericConvert type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_GenericConvert_AddConverter__2">AddConverter(TInput, TOutput)</a></td><td>
添加将对象从 *TInput* 类型转换为 *TOutput* 类型的转换器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_GenericConvert_AddConverterProvider">AddConverterProvider</a></td><td>
添加指定的类型转换器提供者。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_GenericConvert_CanChangeType">CanChangeType</a></td><td>
返回对象能否从 *inputType* 类型转换为 *outputType* 类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_GenericConvert_ChangeType">ChangeType(Object, Type)</a></td><td>
返回指定类型的对象，其值等效于指定对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_GenericConvert_ChangeType__2">ChangeType(TInput, TOutput)(TInput)</a></td><td>
返回指定类型的对象，其值等效于指定对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_GenericConvert_GetConverter">GetConverter(Type, Type)</a></td><td>
获取将对象从 *inputType* 类型转换为 *outputType* 类型的转换器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_GenericConvert_GetConverter__2">GetConverter(TInput, TOutput)()</a></td><td>
获取将对象从 *TInput* 类型转换为 *TOutput* 类型的转换器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_GenericConvert_GetConverterType">GetConverterType</a></td><td>
返回具有指定输入和输出类型的 <a href="https://docs.microsoft.com/dotnet/api/system.converter-2" target="_blank" rel="noopener noreferrer">Converter(TInput, TOutput)</a> 类型。</td></tr></table>&nbsp;
<a href="#genericconvert-类">Back to Top</a>

## Remarks

支持预定义的隐式、显式类型转换，用户自定义类型转换（Implicit 和 Explicit 运算符）， 并可以通过 <a href="M_Cyjb_GenericConvert_AddConverter__2">AddConverter(TInput, TOutput)(Converter(TInput, TOutput))</a> 和 <a href="M_Cyjb_GenericConvert_AddConverterProvider">AddConverterProvider(IConverterProvider)</a> 方法注入额外的类型转换方法。

默认添加了所有类型转换为字符串，和字符串转换为数字、布尔和日期/时间的额外方法。

所有数值类型转换，都会对溢出进行检查，如果数值不在范围内则会抛出异常。


## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />