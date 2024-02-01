# IConverterProvider.GetConverterFrom 方法 
 

返回将对象从 *inputType* 类型转换为 <a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a> 类型的类型转换器。 要求类型转换器是静态方法，不能是实例方法。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
Delegate? GetConverterFrom(
	Type inputType
)
```


#### 参数
&nbsp;<dl><dt>inputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />输入对象的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">Delegate</a><br />将对象从 *inputType* 类型转换为 <a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a> 类型的类型转换器，如果不存在则为 `null`。

## Remarks
返回的委托必须符合 <a href="https://docs.microsoft.com/dotnet/api/system.converter-2" target="_blank" rel="noopener noreferrer">Converter(TInput, TOutput)</a>， 其输入类型是 *inputType*，输出类型是 <a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a>。

## 参见


#### Reference
<a href="T_Cyjb_IConverterProvider">IConverterProvider 接口</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />