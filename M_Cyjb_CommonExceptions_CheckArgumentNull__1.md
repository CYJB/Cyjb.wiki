# CommonExceptions.CheckArgumentNull(*T*) 方法 
 

检查指定参数的值，如果为 `null` 则抛出相应异常。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public static void CheckArgumentNull<T>(
	T value,
	string? paramName = null
)

```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />要检查是否为 `null` 的参数值。</dd><dt>paramName (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />被检查的参数名。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>要检查的参数类型。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_CommonExceptions">CommonExceptions 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />