# GenericConvert.AddConverterProvider 方法 
 

添加指定的类型转换器提供者。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static void AddConverterProvider(
	IConverterProvider provider
)
```


#### 参数
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="T_Cyjb_IConverterProvider">Cyjb.IConverterProvider</a><br />要添加的类型转换器提供者。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*provider* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*provider* 的源类型为 `null`。</td></tr></table>

## Remarks
*provider* 提供的类型转换方法不会覆盖预定义的隐式、显式类型转换和用户自定义的类型转换， 以及任何通过 <a href="M_Cyjb_GenericConvert_AddConverter__2">AddConverter(TInput, TOutput)(Converter(TInput, TOutput))</a> 方法设置的类型转换方法。 对于相同源类型的 <a href="T_Cyjb_IConverterProvider">IConverterProvider</a>，<a href="M_Cyjb_IConverterProvider_GetConverterTo">GetConverterTo(Type)</a> 方法提供的类型转换方法优先级更高，且后设置的优先级更高。

## 参见


#### Reference
<a href="T_Cyjb_GenericConvert">GenericConvert 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />