# UniqueValue(*TValue*) 结构
 

用于需要获取唯一值的情况。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public struct UniqueValue<TValue>

```


#### 类型参数
&nbsp;<dl><dt>TValue</dt><dd>唯一值的类型。</dd></dl>&nbsp;
The UniqueValue(TValue) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UniqueValue_1__ctor">UniqueValue(TValue)()</a></td><td>
初始化 UniqueValue(TValue) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UniqueValue_1__ctor_1">UniqueValue(TValue)(IEqualityComparer(TValue))</a></td><td>
使用指定的比较器初始化 UniqueValue(TValue) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UniqueValue_1__ctor_2">UniqueValue(TValue)(TValue)</a></td><td>
使用指定的初始值初始化 UniqueValue(TValue) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UniqueValue_1__ctor_3">UniqueValue(TValue)(TValue, IEqualityComparer(TValue))</a></td><td>
使用指定的初始值和比较器初始化 UniqueValue(TValue) 类的新实例。</td></tr></table>&nbsp;
<a href="#uniquevalue(*tvalue*)-结构">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_UniqueValue_1_IsAmbig">IsAmbig</a></td><td>
获取被设置的值是否是冲突的。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_UniqueValue_1_IsEmpty">IsEmpty</a></td><td>
获取是否还未设置值。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_UniqueValue_1_IsUnique">IsUnique</a></td><td>
获取被设置的值是否是唯一的。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_UniqueValue_1_Value">Value</a></td><td>
获取或设置唯一的值。</td></tr></table>&nbsp;
<a href="#uniquevalue(*tvalue*)-结构">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank" rel="noopener noreferrer">ValueType</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank" rel="noopener noreferrer">ValueType</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UniqueValue_1_Reset">Reset</a></td><td>
将值重置为未设置状态。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UniqueValue_1_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#uniquevalue(*tvalue*)-结构">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />