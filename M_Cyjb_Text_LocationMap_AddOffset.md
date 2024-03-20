# LocationMap.AddOffset 方法 
 

添加指定的位置偏移映射。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public void AddOffset(
	int offset,
	int mappedOffset
)
```


#### 参数
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要映射的偏移。</dd><dt>mappedOffset</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />映射到的偏移。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*offset* 小于 `0`。</td></tr></table>

## Remarks
假设已有的最后一项映射是从 `x` 映射到 `y`，那么 AddOffset(Int32, Int32) 会添加一项从 `x + *offset*` 到 `y + *mappedOffset*` 的映射。

## 参见


#### Reference
<a href="T_Cyjb_Text_LocationMap">LocationMap 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />