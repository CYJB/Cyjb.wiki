# ReadOnlySetBase(*T*).IsProperSupersetOf 方法 
 

确定当前集合是否为指定集合的真超集合。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public virtual bool IsProperSupersetOf(
	IEnumerable<T> other
)
```


#### 参数
&nbsp;<dl><dt>other</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="T_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1">*T*</a>)<br />要与当前集合进行比较的集合。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果当前集合是 *other* 的真超集合，则为 `true`； 否则为 `false`。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.iset-1.ispropersupersetof#system-collections-generic-iset-1-ispropersupersetof(system-collections-generic-ienumerable((-0)))" target="_blank" rel="noopener noreferrer">ISet(T).IsProperSupersetOf(IEnumerable(T))</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlyset-1.ispropersupersetof#system-collections-generic-ireadonlyset-1-ispropersupersetof(system-collections-generic-ienumerable((-0)))" target="_blank" rel="noopener noreferrer">IReadOnlySet(T).IsProperSupersetOf(IEnumerable(T))</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*other* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1">ReadOnlySetBase(T) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />