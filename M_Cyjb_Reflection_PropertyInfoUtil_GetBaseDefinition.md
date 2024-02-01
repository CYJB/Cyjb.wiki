# PropertyInfoUtil.GetBaseDefinition 方法 
 

返回在派生类中重写的属性，在其直接或间接的基类中首先声明的 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">PropertyInfo</a>。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static PropertyInfo GetBaseDefinition(
	this PropertyInfo property
)
```


#### 参数
&nbsp;<dl><dt>property</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">System.Reflection.PropertyInfo</a><br />要检查的属性。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">PropertyInfo</a><br />当前属性的第一次实现。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">PropertyInfo</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*property* 为 `null`。</td></tr></table>

## Remarks

若当前属性是在接口上声明的，则 GetBaseDefinition(PropertyInfo) 返回当前属性。

若当前属性是在基类中声明的，则 GetBaseDefinition(PropertyInfo) 将以下列方式运行： 如果当前属性重写基类中的虚拟定义，则返回该虚拟定义。如果当前属性是用 `new` 关键字指定的，则返回当前属性。如果当前属性不是在调用 GetBaseDefinition(PropertyInfo) 的对象中定义的， 则返回类结构层次中最高一级的属性定义。


## 参见


#### Reference
<a href="T_Cyjb_Reflection_PropertyInfoUtil">PropertyInfoUtil 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo.getbasedefinition#system-reflection-methodinfo-getbasedefinition" target="_blank" rel="noopener noreferrer">MethodInfo.GetBaseDefinition()</a><br />