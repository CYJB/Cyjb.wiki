# CollectionUtil.AddRange(*T*) 方法 
 

将指定集合的元素添加到当前集合中。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static void AddRange<T>(
	this ICollection<T> collection,
	IEnumerable<T> other
)

```


#### 参数
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.ICollection</a>(*T*)<br />要添加到的集合。</dd><dt>other</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(*T*)<br />要添加的元素集合。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>集合中元素的类型。</dd></dl>

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1" target="_blank" rel="noopener noreferrer">ICollection</a>(*T*)的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*collection* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*other* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />