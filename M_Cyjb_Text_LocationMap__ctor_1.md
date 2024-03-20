# LocationMap 构造函数 (IEnumerable(Tuple(Int32, Int32)), LocationMapType)
 

使用指定的位置映射关系初始化 <a href="T_Cyjb_Text_LocationMap">LocationMap</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public LocationMap(
	IEnumerable<Tuple<int, int>> map,
	LocationMapType type
)
```


#### 参数
&nbsp;<dl><dt>map</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://learn.microsoft.com/dotnet/api/system.tuple-2" target="_blank" rel="noopener noreferrer">Tuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>, <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>))<br />位置映射关系，会将 <a href="https://learn.microsoft.com/dotnet/api/system.tuple-2.item1#system-tuple-2-item1" target="_blank" rel="noopener noreferrer">Item1</a> 映射为 <a href="https://learn.microsoft.com/dotnet/api/system.tuple-2.item2#system-tuple-2-item2" target="_blank" rel="noopener noreferrer">Item2</a>。未列出的值会根据之前最近的映射关系线性变换。</dd><dt>type</dt><dd>Type: <a href="T_Cyjb_Text_LocationMapType">Cyjb.Text.LocationMapType</a><br />映射关系的类型。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>使用偏移映射模式时，偏移小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_LocationMap">LocationMap 类</a><br /><a href="Overload_Cyjb_Text_LocationMap__ctor">LocationMap 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />