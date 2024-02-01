# TypeUtil.GetEncompassingType 方法 
 

返回 *types* 中能够包含其它所有类型的类型（可以从其它所有类型隐式转换而来）。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static Type? GetEncompassingType(
	IEnumerable<Type> types
)
```


#### 参数
&nbsp;<dl><dt>types</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a>)<br />类型集合。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a><br />*types* 中能够包含其它所有类型的类型，如果不存在则为 `null`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*types* 为 `null`。</td></tr></table>

## Remarks
若 A 类型可以隐式类型转换（指预定义的类型转换）为 B 类型，那么就称 A 被 B 包含，而 B 包含 A。

## 参见


#### Reference
<a href="T_Cyjb_TypeUtil">TypeUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />