# ReadOnlySetBase(*T*).CountElements 方法 
 

确定当前集与指定集合相比，相同的和未包含的元素数目。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
protected virtual (int sameCount, int unfoundCount) CountElements(
	IEnumerable<T> other,
	bool returnIfUnfound
)
```


#### 参数
&nbsp;<dl><dt>other</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="T_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1">*T*</a>)<br />要与当前集进行比较的集合。</dd><dt>returnIfUnfound</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否遇到未包含的元素就返回。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.valuetuple-2" target="_blank" rel="noopener noreferrer">ValueTuple</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>, <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>)<br />当前集合中相同元素和为包含的元素数目。

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1">ReadOnlySetBase(T) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />