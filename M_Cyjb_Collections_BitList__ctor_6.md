# BitList 构造函数 (Int32, Boolean)
 

初始化 <a href="T_Cyjb_Collections_BitList">BitList</a> 类的新实例，该实例包含指定数目的位值，并设定为指定的初始值。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public BitList(
	int length,
	bool defaultValue
)
```


#### 参数
&nbsp;<dl><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />新 <a href="T_Cyjb_Collections_BitList">BitList</a> 中的位值数目。</dd><dt>defaultValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />要分配给每个位值的布尔值。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*length* 小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_BitList">BitList 类</a><br /><a href="Overload_Cyjb_Collections_BitList__ctor">BitList 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />