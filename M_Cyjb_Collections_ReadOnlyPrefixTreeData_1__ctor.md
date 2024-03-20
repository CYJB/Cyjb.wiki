# ReadOnlyPrefixTreeData(*TValue*) 构造函数 
 

初始化只读前缀的数据。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public ReadOnlyPrefixTreeData(
	KeyValuePair<string, TValue>[] items,
	int[] nodes,
	int[] trans
)
```


#### 参数
&nbsp;<dl><dt>items</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.keyvaluepair-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.KeyValuePair</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, <a href="T_Cyjb_Collections_ReadOnlyPrefixTreeData_1">*TValue*</a>)[]<br />前缀树包含的元素。</dd><dt>nodes</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a>[]<br />前缀树的节点列表。</dd><dt>trans</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a>[]<br />前缀树的转移列表。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ReadOnlyPrefixTreeData_1">ReadOnlyPrefixTreeData(TValue) 结构</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />