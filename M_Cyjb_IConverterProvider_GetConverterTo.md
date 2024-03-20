# IConverterProvider.GetConverterTo 方法 
 

返回将对象从 <a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a> 类型转换为 *outputType* 类型的类型转换器。 要求类型转换器是静态方法，不能是实例方法。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
Delegate? GetConverterTo(
	Type outputType
)
```


#### 参数
&nbsp;<dl><dt>outputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要将输入对象转换到的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">Delegate</a><br />将对象从 <a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a> 类型转换为 *outputType* 类型的类型转换器，如果不存在则为 `null`。

## Remarks
返回的委托必须符合 <a href="https://docs.microsoft.com/dotnet/api/system.converter-2" target="_blank" rel="noopener noreferrer">Converter(TInput, TOutput)</a>， 其输入类型是 <a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a>，输出类型是 *outputType*。

## 参见


#### Reference
<a href="T_Cyjb_IConverterProvider">IConverterProvider 接口</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />