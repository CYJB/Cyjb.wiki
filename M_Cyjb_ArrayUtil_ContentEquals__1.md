# ArrayUtil.ContentEquals(*T*) 方法 
 

返回当前数组是否与指定数组包含同样内容。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static bool ContentEquals<T>(
	this T[]? array,
	T[]? other
)

```


#### 参数
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />要比较的当前数组。</dd><dt>other</dt><dd>Type: *T*[]<br />要比较的另一数组。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>数组的元素类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />数组内容是否一致。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_ArrayUtil">ArrayUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />