# GenericConvert.ChangeType 方法 (Object, Type)
 

返回指定类型的对象，其值等效于指定对象。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static Object? ChangeType(
	Object? value,
	Type outputType
)
```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />要转换的对象。</dd><dt>outputType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要将 *value* 转换到的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a><br />一个对象，其类型为 *outputType*， 并且其值等效于 *value*。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*outputType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidcastexception" target="_blank" rel="noopener noreferrer">InvalidCastException</a></td><td>*value* 为 `null`， 而且 *outputType* 是值类型。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidcastexception" target="_blank" rel="noopener noreferrer">InvalidCastException</a></td><td>不支持此转换。</td></tr></table>

## Remarks
尽可能使用泛型方法 <a href="M_Cyjb_GenericConvert_ChangeType__2">ChangeType(TInput, TOutput)(TInput)</a>，这样可以避免额外的类型转换。

## 参见


#### Reference
<a href="T_Cyjb_GenericConvert">GenericConvert 类</a><br /><a href="Overload_Cyjb_GenericConvert_ChangeType">ChangeType 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />