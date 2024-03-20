# PropertyInfoUtil.GetIndexParameterTypes 方法 
 

返回当前属性的索引参数类型列表。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static Type[] GetIndexParameterTypes(
	this PropertyInfo property
)
```


#### 参数
&nbsp;<dl><dt>property</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">System.Reflection.PropertyInfo</a><br />要获取索引参数类型列表的属性。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a>[]<br />属性的参数类型列表。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">PropertyInfo</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*property* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_PropertyInfoUtil">PropertyInfoUtil 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />