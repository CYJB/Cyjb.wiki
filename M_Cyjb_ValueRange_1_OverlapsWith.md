# ValueRange(*T*).OverlapsWith 方法 
 

返回指定的 <a href="T_Cyjb_ValueRange_1">ValueRange(T)</a> 是否与当前范围存在重叠。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool OverlapsWith(
	ValueRange<T> range
)
```


#### 参数
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_Cyjb_ValueRange_1">Cyjb.ValueRange</a>(<a href="T_Cyjb_ValueRange_1">*T*</a>)<br />要检查的范围。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果指定的范围与当前范围存在重叠，则为 `true`；否则为 `false`。 对于空的范围，也会返回 `false`。

## 参见


#### Reference
<a href="T_Cyjb_ValueRange_1">ValueRange(T) 结构</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />