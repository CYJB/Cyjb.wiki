# UnorderedHashCode.Add(*T*) 方法 (*T*, IEqualityComparer(*T*))
 

将指定值添加到无序哈希代码，指定提供哈希代码的方法。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public void Add<T>(
	T value,
	IEqualityComparer<T>? comparer
)

```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />要添加到哈希代码的值。</dd><dt>comparer</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEqualityComparer</a>(*T*)<br />使用 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1" target="_blank" rel="noopener noreferrer">IEqualityComparer(T)</a> 计算哈希代码。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>要添加到无序哈希代码的值的类型。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_UnorderedHashCode">UnorderedHashCode 结构</a><br /><a href="Overload_Cyjb_UnorderedHashCode_Add">Add 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />