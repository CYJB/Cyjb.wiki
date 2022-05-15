# CommonExceptions.InvalidCast 方法 (Type, Type)
 

返回一种类型不能转换为另一种类型的异常。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.3

## 语法

**C#**<br />
``` C#
public static InvalidCastException InvalidCast(
	Type fromType,
	Type toType
)
```


#### 参数
&nbsp;<dl><dt>fromType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />转换的源类型。</dd><dt>toType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />转换的目标类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.invalidcastexception" target="_blank" rel="noopener noreferrer">InvalidCastException</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.invalidcastexception" target="_blank" rel="noopener noreferrer">InvalidCastException</a> 对象。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*fromType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*toType* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_CommonExceptions">CommonExceptions 类</a><br /><a href="Overload_Cyjb_CommonExceptions_InvalidCast">InvalidCast 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />