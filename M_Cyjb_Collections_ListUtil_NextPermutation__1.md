# ListUtil.NextPermutation(*T*) 方法 
 

将当前列表中的元素变换为下一排列。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static bool NextPermutation<T>(
	this IList<T> list,
	Comparer<T>? comparer = null
)

```


#### 参数
&nbsp;<dl><dt>list</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IList</a>(*T*)<br />要变换为下一排列的列表。</dd><dt>comparer (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.comparer-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.Comparer</a>(*T*)<br />列表元素的比较器。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>*list* 中的元素的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果排列存在，则为 `true`；否则变换为首个排列并返回 `false`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList</a>(*T*)的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_Collections_ListUtil">ListUtil 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />