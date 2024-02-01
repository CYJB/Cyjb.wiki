# LinePosition 结构
 

表示行位置。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public readonly struct LinePosition : IComparable<LinePosition>, 
	IEquatable<LinePosition>
```

The LinePosition type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LinePosition__ctor">LinePosition(Int32, Int32)</a></td><td>
使用的行号的字符位置初始化。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LinePosition__ctor_1">LinePosition(Int32, Int32, Int32)</a></td><td>
使用的行号、字符位置和列号初始化。</td></tr></table>&nbsp;
<a href="#lineposition-结构">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_LinePosition_Character">Character</a></td><td>
行内的字符位置，从 `0` 开始。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_LinePosition_Column">Column</a></td><td>
列号，从 `1` 开始。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_LinePosition_Line">Line</a></td><td>
行号，从 `1` 开始。</td></tr></table>&nbsp;
<a href="#lineposition-结构">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LinePosition_CompareTo">CompareTo</a></td><td>
将当前对象与同一类型的另一个对象进行比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LinePosition_Equals">Equals(LinePosition)</a></td><td>
返回当前对象是否等于同一类型的另一对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LinePosition_Equals_1">Equals(Object)</a></td><td>
返回当前对象是否等于另一对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LinePosition_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希值。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LinePosition_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#lineposition-结构">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_LinePosition_op_Equality">Equality</a></td><td>
返回指定的 LinePosition 是否相等。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_LinePosition_op_GreaterThan">GreaterThan</a></td><td>
返回一个 LinePosition 对象是否大于另一个 LinePosition 对象。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_LinePosition_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
返回一个 LinePosition 对象是否大于等于另一个 LinePosition 对象。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_LinePosition_op_Inequality">Inequality</a></td><td>
返回指定的 LinePosition 是否不相等。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_LinePosition_op_LessThan">LessThan</a></td><td>
返回一个 LinePosition 对象是否小于另一个 LinePosition 对象。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_LinePosition_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
返回一个 LinePosition 对象是否小于等于另一个 LinePosition 对象。</td></tr></table>&nbsp;
<a href="#lineposition-结构">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />