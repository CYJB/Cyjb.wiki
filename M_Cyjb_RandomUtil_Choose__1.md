# RandomUtil.Choose(*T*) 方法 
 

随机返回数组的某一项。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public static T Choose<T>(
	this Random random,
	params T[] items
)

```


#### 参数
&nbsp;<dl><dt>random</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.random" target="_blank" rel="noopener noreferrer">System.Random</a><br />随机数发生器。</dd><dt>items</dt><dd>Type: *T*[]<br />随机选择的数组。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:Cyjb.RandomUtil.Choose``1(System.Random,``0[])"\]</dd></dl>

#### 返回值
Type: *T*<br />数组的随机项。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.random" target="_blank" rel="noopener noreferrer">Random</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*items* 是空数组。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_RandomUtil">RandomUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />