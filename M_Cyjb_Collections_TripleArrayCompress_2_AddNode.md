# TripleArrayCompress(*TCur*, *TNext*).AddNode 方法 
 

添加指定的节点。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public int AddNode(
	TCur currentNode,
	IEnumerable<KeyValuePair<int, TNext>> children
)
```


#### 参数
&nbsp;<dl><dt>currentNode</dt><dd>Type: <a href="T_Cyjb_Collections_TripleArrayCompress_2">*TCur*</a><br />当前节点。</dd><dt>children</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.keyvaluepair-2" target="_blank" rel="noopener noreferrer">KeyValuePair</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>, <a href="T_Cyjb_Collections_TripleArrayCompress_2">*TNext*</a>))<br />子节点列表，会被多次遍历因此请视情况使用缓存。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />指定节点的基线索引。

## 参见


#### Reference
<a href="T_Cyjb_Collections_TripleArrayCompress_2">TripleArrayCompress(TCur, TNext) 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />