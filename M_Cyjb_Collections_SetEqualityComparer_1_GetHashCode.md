# SetEqualityComparer(*T*).GetHashCode 方法 (ISet(*T*))
 

返回指定对象的哈希代码，使用 MurmurHash3 的无序版本。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.3

## 语法

**C#**<br />
``` C#
public override int GetHashCode(
	ISet<T> obj
)
```


#### 参数
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.iset-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.ISet</a>(<a href="T_Cyjb_Collections_SetEqualityComparer_1">*T*</a>)<br />将为其返回哈希代码。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />指定对象的哈希代码。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.iequalitycomparer-1.gethashcode#system-collections-generic-iequalitycomparer-1-gethashcode(-0)" target="_blank" rel="noopener noreferrer">IEqualityComparer(T).GetHashCode(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*obj* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_SetEqualityComparer_1">SetEqualityComparer(T) 类</a><br /><a href="Overload_Cyjb_Collections_SetEqualityComparer_1_GetHashCode">GetHashCode 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />