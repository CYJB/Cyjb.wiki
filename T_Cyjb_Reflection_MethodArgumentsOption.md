# MethodArgumentsOption 枚举
 

方法实参的选项。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
[FlagsAttribute]
public enum MethodArgumentsOption
```


## 成员
&nbsp;<table><tr><th></th><th>成员名称</th><th>值</th><th>说明</th></tr><tr><td /><td target="F:Cyjb.Reflection.MethodArgumentsOption.None">**None**</td><td>0</td><td>无任何选项。</td></tr><tr><td /><td target="F:Cyjb.Reflection.MethodArgumentsOption.ContainsInstance">**ContainsInstance**</td><td>1</td><td>方法的第一个实参表示方法实例。</td></tr><tr><td /><td target="F:Cyjb.Reflection.MethodArgumentsOption.OptionalParamBinding">**OptionalParamBinding**</td><td>2</td><td>对可选参数进行绑定。</td></tr><tr><td /><td target="F:Cyjb.Reflection.MethodArgumentsOption.Explicit">**Explicit**</td><td>4</td><td>类型检查时，使用显式类型转换，而不是默认的隐式类型转换。</td></tr><tr><td /><td target="F:Cyjb.Reflection.MethodArgumentsOption.ConvertRefType">**ConvertRefType**</td><td>8</td><td>允许对按引用传递的类型进行类型转换。</td></tr><tr><td /><td target="F:Cyjb.Reflection.MethodArgumentsOption.OptionalAndExplicit">**OptionalAndExplicit**</td><td>6</td><td>对可选参数进行绑定，且使用显式类型转换。</td></tr><tr><td /><td target="F:Cyjb.Reflection.MethodArgumentsOption.VarArgsParamBinding">**VarArgsParamBinding**</td><td>16</td><td>对可变参数（VarArgs）进行绑定，注意 <a href="https://docs.microsoft.com/dotnet/api/system.type.invokemember#system-type-invokemember(system-string-system-reflection-bindingflags-system-reflection-binder-system-object-system-object())" target="_blank" rel="noopener noreferrer">InvokeMember(String, BindingFlags, Binder, Object, Object[])</a> 并不支持可变参数。</td></tr></table>

## 参见


#### Reference
<a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />