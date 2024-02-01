# CommonExceptions.ArgumentOutOfRange 方法 (Object, Object, Object, String)
 

返回参数超出范围的异常。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static ArgumentOutOfRangeException ArgumentOutOfRange(
	Object actualValue,
	Object begin,
	Object end,
	string? paramName = null
)
```


#### 参数
&nbsp;<dl><dt>actualValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />导致此异常的参数值。</dd><dt>begin</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />参数有效范围的起始值。</dd><dt>end</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />参数有效范围的结束值。</dd><dt>paramName (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />超出范围的参数名称。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a> 对象。

## 参见


#### Reference
<a href="T_Cyjb_CommonExceptions">CommonExceptions 类</a><br /><a href="Overload_Cyjb_CommonExceptions_ArgumentOutOfRange">ArgumentOutOfRange 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />