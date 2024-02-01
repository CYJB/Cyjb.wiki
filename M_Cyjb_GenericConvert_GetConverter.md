# GenericConvert.GetConverter 方法 (Type, Type)
 

获取将对象从 *inputType* 类型转换为 *outputType* 类型的转换器。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static Converter<Object?, Object?>? GetConverter(
	Type inputType,
	Type outputType
)
```


#### 参数
&nbsp;<dl><dt>inputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要转换的对象的类型。</dd><dt>outputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要将输入对象转换到的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.converter-2" target="_blank" rel="noopener noreferrer">Converter</a>(<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>, <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)<br />将对象从 *inputType* 类型转换为 *outputType* 类型的转换器。 如果不存在则为 `null`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*inputType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*outputType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*inputType* 包含泛型参数。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*outputType* 包含泛型参数。</td></tr></table>

## Remarks
尽可能使用泛型方法 <a href="M_Cyjb_GenericConvert_GetConverter__2">GetConverter(TInput, TOutput)()</a>，这样可以避免额外的类型转换。

## 参见


#### Reference
<a href="T_Cyjb_GenericConvert">GenericConvert 类</a><br /><a href="Overload_Cyjb_GenericConvert_GetConverter">GetConverter 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />