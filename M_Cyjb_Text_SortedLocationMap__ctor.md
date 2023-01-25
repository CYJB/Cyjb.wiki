# SortedLocationMap 构造函数 
 

使用指定的位置映射关系初始化 <a href="T_Cyjb_Text_SortedLocationMap">SortedLocationMap</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.13

## 语法

**C#**<br />
``` C#
public SortedLocationMap(
	IEnumerable<Tuple<int, int>> map
)
```


#### 参数
&nbsp;<dl><dt>map</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://learn.microsoft.com/dotnet/api/system.tuple-2" target="_blank" rel="noopener noreferrer">Tuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>, <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>))<br />位置映射关系，会将 <a href="https://learn.microsoft.com/dotnet/api/system.tuple-2.item1#system-tuple-2-item1" target="_blank" rel="noopener noreferrer">Item1</a> 映射为 <a href="https://learn.microsoft.com/dotnet/api/system.tuple-2.item2#system-tuple-2-item2" target="_blank" rel="noopener noreferrer">Item2</a>。未列出的值会根据之前最近的映射关系线性变换。</dd></dl>

## 示例
假设映射关系是 `{0, 10}`，会将索引 `0` 映射到 `10`， 索引 `1` 映射到 `11`，索引 `10` 映射到 `20`，并依此类推。

## 参见


#### Reference
<a href="T_Cyjb_Text_SortedLocationMap">SortedLocationMap 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />