# ReadOnlyCollectionBase(*T*).CopyTo 方法 
 

从特定的 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 索引处开始，将当前集合 的元素复制到一个 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 中。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.3

## 语法

**C#**<br />
``` C#
public void CopyTo(
	T[] array,
	int arrayIndex
)
```


#### 参数
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1">*T*</a>[]<br />从当前集合复制的元素的目标位置的一维 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a>。*array* 必须具有从零开始的索引。</dd><dt>arrayIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />*array* 中从零开始的索引，在此处开始复制。</dd></dl>

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1.copyto#system-collections-generic-icollection-1-copyto(-0()-system-int32)" target="_blank" rel="noopener noreferrer">ICollection(T).CopyTo(T[], Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*array* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*arrayIndex* 小于零。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*array* 是多维的。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td><a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a> 中的元素数目大于从 *arrayIndex* 到目标 *array* 末尾之间的可用空间。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>源当前集合 的类型无法自动转换为目标 *array* 的类型。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1">ReadOnlyCollectionBase(T) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />