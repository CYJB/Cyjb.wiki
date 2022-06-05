# ValueRange(*T*) 结构
 

表示值的范围。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.4

## 语法

**C#**<br />
``` C#
public readonly struct ValueRange<T> : IComparable<ValueRange<T>>, 
	IEquatable<ValueRange<T>>
where T : Object, IComparable<T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>值的类型。</dd></dl>&nbsp;
The ValueRange(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1__ctor">ValueRange(T)</a></td><td>
使用指定的起始值和结束值初始化。</td></tr></table>&nbsp;
<a href="#valuerange(*t*)-结构">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_ValueRange_1_End">End</a></td><td>
范围的结束值（包含）。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_ValueRange_1_Start">Start</a></td><td>
范围的起始值（包含）。</td></tr></table>&nbsp;
<a href="#valuerange(*t*)-结构">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_CompareTo">CompareTo</a></td><td>
将当前对象与同一类型的另一个对象进行比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_Contains_1">Contains(T)</a></td><td>
返回指定的位置是否包含在当前范围中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_Contains">Contains(ValueRange(T))</a></td><td>
返回指定的 ValueRange(T) 是否完全包含在当前范围中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_Deconstruct">Deconstruct</a></td><td>
解构当前范围。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_Equals_1">Equals(Object)</a></td><td> (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_Equals">Equals(ValueRange(T))</a></td><td /></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_GetHashCode">GetHashCode</a></td><td> (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_Overlap">Overlap</a></td><td>
返回当前范围与指定 ValueRange(T) 的重叠范围，如果不存在则为 `null`。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_OverlapsWith">OverlapsWith</a></td><td>
返回指定的 ValueRange(T) 是否与当前范围存在重叠。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_ValueRange_1_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#valuerange(*t*)-结构">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_ValueRange_1_op_Equality">Equality</a></td><td /></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_ValueRange_1_op_GreaterThan">GreaterThan</a></td><td>
返回一个 ValueRange(T) 对象是否大于另一个 ValueRange(T) 对象。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_ValueRange_1_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
返回一个 ValueRange(T) 对象是否大于等于另一个 ValueRange(T) 对象。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_ValueRange_1_op_Inequality">Inequality</a></td><td /></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_ValueRange_1_op_LessThan">LessThan</a></td><td>
返回一个 ValueRange(T) 对象是否小于另一个 ValueRange(T) 对象。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_ValueRange_1_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
返回一个 ValueRange(T) 对象是否小于等于另一个 ValueRange(T) 对象。</td></tr></table>&nbsp;
<a href="#valuerange(*t*)-结构">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />