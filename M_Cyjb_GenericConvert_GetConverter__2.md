# GenericConvert.GetConverter(*TInput*, *TOutput*) 方法 
 

获取将对象从 *TInput* 类型转换为 *TOutput* 类型的转换器。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static Converter<TInput, TOutput>? GetConverter<TInput, TOutput>()

```


#### 类型参数
&nbsp;<dl><dt>TInput</dt><dd>输入对象的类型。</dd><dt>TOutput</dt><dd>输出对象的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.converter-2" target="_blank" rel="noopener noreferrer">Converter</a>(*TInput*, *TOutput*)<br />将对象从 *TInput* 类型转换为 *TOutput* 类型的转换器。 如果不存在则为 `null`。

## 参见


#### Reference
<a href="T_Cyjb_GenericConvert">GenericConvert 类</a><br /><a href="Overload_Cyjb_GenericConvert_GetConverter">GetConverter 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />