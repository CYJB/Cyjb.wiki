# GenericConvert.AddConverter(*TInput*, *TOutput*) 方法 
 

添加将对象从 *TInput* 类型转换为 *TOutput* 类型的转换器。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static void AddConverter<TInput, TOutput>(
	Converter<TInput, TOutput> converter
)

```


#### 参数
&nbsp;<dl><dt>converter</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.converter-2" target="_blank" rel="noopener noreferrer">System.Converter</a>(*TInput*, *TOutput*)<br />将对象从 *TInput* 类型转换为 *TOutput* 类型的转换器。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>TInput</dt><dd>输入对象的类型。</dd><dt>TOutput</dt><dd>输出对象的类型。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*converter* 为 `null`。</td></tr></table>

## Remarks
*converter* 不会覆盖预定义的隐式、显式类型转换和用户自定义的类型转换。 对于相同输入/输出类型的 *converter*，后设置的会覆盖先设置的，以及任何 <a href="T_Cyjb_IConverterProvider">IConverterProvider</a> 提供的类型转换方法。

## 参见


#### Reference
<a href="T_Cyjb_GenericConvert">GenericConvert 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />