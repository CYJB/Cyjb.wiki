# ArrayUtil.Reverse(*T*) 方法 (*T*[], Int32, Int32)
 

翻转指定数组的指定部分。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static T[] Reverse<T>(
	this T[] array,
	int index,
	int length
)

```


#### 参数
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />要翻转的数组。</dd><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要翻转部分的起始索引。</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要翻转部分的长度。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>数组中元素的类型。</dd></dl>

#### 返回值
Type: *T*[]<br />翻转完毕的数组。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*array* 为`null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 或 *length* 小于零。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 加 *length* 之和大于数组的长度。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_ArrayUtil">ArrayUtil 类</a><br /><a href="Overload_Cyjb_ArrayUtil_Reverse">Reverse 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />