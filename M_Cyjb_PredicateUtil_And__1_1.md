# PredicateUtil.And(*T*) 方法 (Predicate(*T*), Predicate(*T*)[])
 

返回要求当前条件与指定条件进行同时满足的条件。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static Predicate<T> And<T>(
	this Predicate<T> predicate,
	params Predicate<T>[] others
)

```


#### 参数
&nbsp;<dl><dt>predicate</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.predicate-1" target="_blank" rel="noopener noreferrer">System.Predicate</a>(*T*)<br />当前条件。</dd><dt>others</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.predicate-1" target="_blank" rel="noopener noreferrer">System.Predicate</a>(*T*)[]<br />其它条件。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>要比较的对象的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.predicate-1" target="_blank" rel="noopener noreferrer">Predicate</a>(*T*)<br />要求当前条件与指定条件进行同时满足的条件。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.predicate-1" target="_blank" rel="noopener noreferrer">Predicate</a>(*T*)的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*predicate* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*others* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_PredicateUtil">PredicateUtil 类</a><br /><a href="Overload_Cyjb_PredicateUtil_And">And 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />