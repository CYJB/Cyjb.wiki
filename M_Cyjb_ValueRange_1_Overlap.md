# ValueRange(*T*).Overlap 方法 
 

返回当前范围与指定 <a href="T_Cyjb_ValueRange_1">ValueRange(T)</a> 的重叠范围，如果不存在则为 `null`。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public ValueRange<T>? Overlap(
	ValueRange<T> range
)
```


#### 参数
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_Cyjb_ValueRange_1">Cyjb.ValueRange</a>(<a href="T_Cyjb_ValueRange_1">*T*</a>)<br />要检查的范围。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">Nullable</a>(<a href="T_Cyjb_ValueRange_1">ValueRange</a>(<a href="T_Cyjb_ValueRange_1">*T*</a>))<br />当前范围与指定范围重叠的部分，如果不存在则为 `null`。

## 参见


#### Reference
<a href="T_Cyjb_ValueRange_1">ValueRange(T) 结构</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />