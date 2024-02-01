# ArrayUtil.Resize(*T*) 方法 (*T*[], Int32, *T*)
 

将当前数组更改为指定的新大小，并返回新数组。使用 *value* 填充额外位置。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static T[] Resize<T>(
	this T[] array,
	int newSize,
	T value
)

```


#### 参数
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />要调整大小的数组。</dd><dt>newSize</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要调整到的长度，如果小于等于当前数组的长度，则忽略其余元素。</dd><dt>value</dt><dd>Type: *T*<br />要用于填充额外位置的数据。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>数组中元素的类型。</dd></dl>

#### 返回值
Type: *T*[]<br />调整得到的新数组；如果 *newSize* 小于原数组的长度，则忽略其余元素。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*array* 为`null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_ArrayUtil">ArrayUtil 类</a><br /><a href="Overload_Cyjb_ArrayUtil_Resize">Resize 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />