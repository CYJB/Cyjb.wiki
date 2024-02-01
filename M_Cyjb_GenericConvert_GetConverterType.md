# GenericConvert.GetConverterType 方法 
 

返回具有指定输入和输出类型的 <a href="https://docs.microsoft.com/dotnet/api/system.converter-2" target="_blank" rel="noopener noreferrer">Converter(TInput, TOutput)</a> 类型。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static Type GetConverterType(
	Type inputType,
	Type outputType
)
```


#### 参数
&nbsp;<dl><dt>inputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要转换的对象的类型。</dd><dt>outputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要将输入对象转换到的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a><br />具有指定输入和输出类型的 <a href="https://docs.microsoft.com/dotnet/api/system.converter-2" target="_blank" rel="noopener noreferrer">Converter(TInput, TOutput)</a> 类型。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*inputType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*outputType* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_GenericConvert">GenericConvert 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />