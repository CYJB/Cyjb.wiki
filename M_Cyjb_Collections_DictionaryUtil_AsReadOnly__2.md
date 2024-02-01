# DictionaryUtil.AsReadOnly(*TKey*, *TValue*) 方法 
 

返回当前字典的只读包装。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static IReadOnlyDictionary<TKey, TValue> AsReadOnly<TKey, TValue>(
	this IDictionary<TKey, TValue> dict
)

```


#### 参数
&nbsp;<dl><dt>dict</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.idictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IDictionary</a>(*TKey*, *TValue*)<br />要被包装的字典。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>TKey</dt><dd>字典中键的类型。</dd><dt>TValue</dt><dd>字典中值的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary</a>(*TKey*, *TValue*)<br />当前字典的只读包装。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.idictionary-2" target="_blank" rel="noopener noreferrer">IDictionary</a>(*TKey*, *TValue*)的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_Collections_DictionaryUtil">DictionaryUtil 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />