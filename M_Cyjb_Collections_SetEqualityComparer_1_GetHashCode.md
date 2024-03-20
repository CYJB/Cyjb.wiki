# SetEqualityComparer(*T*).GetHashCode 方法 (IReadOnlySet(*T*))
 

返回指定对象的哈希代码，使用 MurmurHash3 的无序版本。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public override int GetHashCode(
	IReadOnlySet<T> set
)
```


#### 参数
&nbsp;<dl><dt>set</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlyset-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IReadOnlySet</a>(<a href="T_Cyjb_Collections_SetEqualityComparer_1">*T*</a>)<br />将为其返回哈希代码的集合。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />指定集合的哈希代码。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1.gethashcode#system-collections-generic-iequalitycomparer-1-gethashcode(-0)" target="_blank" rel="noopener noreferrer">IEqualityComparer(T).GetHashCode(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*set* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_SetEqualityComparer_1">SetEqualityComparer(T) 类</a><br /><a href="Overload_Cyjb_Collections_SetEqualityComparer_1_GetHashCode">GetHashCode 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />