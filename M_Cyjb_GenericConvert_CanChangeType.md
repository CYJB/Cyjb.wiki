# GenericConvert.CanChangeType 方法 
 

返回对象能否从 *inputType* 类型转换为 *outputType* 类型。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static bool CanChangeType(
	Type inputType,
	Type outputType
)
```


#### 参数
&nbsp;<dl><dt>inputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要转换的对象的类型。</dd><dt>outputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要将输入对象转换到的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果对象能够从 *inputType* 类型转换为 *outputType* 类型， 则为 `true`。否则为 `false`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*inputType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*outputType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*inputType* 包含泛型参数。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*outputType* 包含泛型参数。</td></tr></table>

## Remarks
与 <a href="M_Cyjb_TypeUtil_IsImplicitFrom">IsImplicitFrom(Type, Type)</a> 或 <a href="M_Cyjb_TypeUtil_IsExplicitFrom">IsExplicitFrom(Type, Type)</a> 不同， 这里会考虑预定义的隐式、显式类型转换，用户自定义的类型转换（包括 `implicit` 和 `explicit`）， 以及通过 <a href="M_Cyjb_GenericConvert_AddConverter__2">AddConverter(TInput, TOutput)(Converter(TInput, TOutput))</a> 和 <a href="M_Cyjb_GenericConvert_AddConverterProvider">AddConverterProvider(IConverterProvider)</a> 方法注册的类型转换方法。

## 参见


#### Reference
<a href="T_Cyjb_GenericConvert">GenericConvert 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />