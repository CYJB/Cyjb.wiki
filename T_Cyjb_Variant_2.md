# Variant(*T1*, *T2*) 类
 

提供保有可选类型之一的值的能力。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Variant(T1, T2)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Variant_3">Cyjb.Variant(T1, T2, T3)</a><br />
**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public class Variant<T1, T2>

```


#### 类型参数
&nbsp;<dl><dt>T1</dt><dd>第一个可选类型。</dd><dt>T2</dt><dd>第二个可选类型。</dd></dl>&nbsp;
The Variant(T1, T2) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Variant_2__ctor">Variant(T1, T2)(Int32)</a></td><td>
使用指定的值索引初始化 Variant(T1, T2) 结构的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Variant_2__ctor_1">Variant(T1, T2)(T1)</a></td><td>
使用指定的值初始化 Variant(T1, T2) 结构的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Variant_2__ctor_2">Variant(T1, T2)(T2)</a></td><td>
使用指定的值初始化 Variant(T1, T2) 结构的新实例。</td></tr></table>&nbsp;
<a href="#variant(*t1*,-*t2*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Variant_2_Value">Value</a></td><td>
获取或设置当前实例保存的值。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Variant_2_ValueType">ValueType</a></td><td>
获取值的类型。</td></tr></table>&nbsp;
<a href="#variant(*t1*,-*t2*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Variant_2_ResetValue">ResetValue</a></td><td>
重置所有值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Variant_2_SetValue">SetValue(T1)</a></td><td>
设置当前对象的值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Variant_2_SetValue_1">SetValue(T2)</a></td><td>
设置当前对象的值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Variant_2_TryGetValue">TryGetValue(T1)</a></td><td>
检查当前对象的值是否是 *T1*，如果是则返回其值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Variant_2_TryGetValue_1">TryGetValue(T2)</a></td><td>
检查当前对象的值是否是 *T2*，如果是则返回其值。</td></tr></table>&nbsp;
<a href="#variant(*t1*,-*t2*)-类">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Variant_2_op_Explicit">Explicit(Variant(T1, T2) to T1)</a></td><td>
允许从 Variant(T1, T2) 显式转换为 *T1*。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Variant_2_op_Explicit_1">Explicit(Variant(T1, T2) to T2)</a></td><td>
允许从 Variant(T1, T2) 显式转换为 *T2*。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Variant_2_op_Implicit">Implicit(T1 to Variant(T1, T2))</a></td><td>
允许从 *T1* 隐式转换为 Variant(T1, T2)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Variant_2_op_Implicit_1">Implicit(T2 to Variant(T1, T2))</a></td><td>
允许从 *T2* 隐式转换为 Variant(T1, T2)。</td></tr></table>&nbsp;
<a href="#variant(*t1*,-*t2*)-类">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![受保护的字段](media/protfield.gif "受保护的字段")</td><td><a href="F_Cyjb_Variant_2_index">index</a></td><td>
值的索引。</td></tr></table>&nbsp;
<a href="#variant(*t1*,-*t2*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />