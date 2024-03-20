# ListUtil.BinarySearch(*TSource*, *TResult*) 方法 (IList(*TSource*), Int32, Int32, *TResult*, Func(*TSource*, *TResult*), IComparer(*TResult*))
 

在排序 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList(T)</a> 的某个范围中搜索特定元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static int BinarySearch<TSource, TResult>(
	this IList<TSource> list,
	int index,
	int length,
	TResult value,
	Func<TSource, TResult> selector,
	IComparer<TResult>? comparer = null
)

```


#### 参数
&nbsp;<dl><dt>list</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IList</a>(*TSource*)<br />要搜索的排序 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList(T)</a>。</dd><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要搜索的范围的起始索引。</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要搜索的范围的长度。</dd><dt>value</dt><dd>Type: *TResult*<br />要搜索的元素。</dd><dt>selector</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.func-2" target="_blank" rel="noopener noreferrer">System.Func</a>(*TSource*, *TResult*)<br />用于从元素投影的函数。</dd><dt>comparer (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icomparer-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IComparer</a>(*TResult*)<br />比较投影结果时要使用的 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icomparer-1" target="_blank" rel="noopener noreferrer">IComparer(T)</a> 实现。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>TSource</dt><dd>列表元素的类型。</dd><dt>TResult</dt><dd>要投影到的新类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />如果找到 *value*，则为指定 *list* 中的指定 *value* 的索引。如果找不到 *value* 且 *value* 小于 *list* 中的一个或多个元素， 则为一个负数，该负数是大于 *value* 的第一个元素的索引的按位求补。 如果找不到 *value* 且 *value* 大于 *list* 中的任何元素，则为一个负数，该负数是（最后一个元素的索引加 1）的按位求补。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList</a>(*TSource*)的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*list* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*selector* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 或 *length* 小于 `0`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*index* 和 *length* 不指定 *list* 中的有效范围。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidoperationexception" target="_blank" rel="noopener noreferrer">InvalidOperationException</a></td><td>*comparer* 为 `null`， 且 *TResult* 类型没有实现 <a href="https://docs.microsoft.com/dotnet/api/system.icomparable-1" target="_blank" rel="noopener noreferrer">IComparable(T)</a> 泛型接口。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ListUtil">ListUtil 类</a><br /><a href="Overload_Cyjb_Collections_ListUtil_BinarySearch">BinarySearch 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />