# TypeUtil 方法
 

The <a href="T_Cyjb_TypeUtil">TypeUtil</a> type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")![代码示例](media/CodeExample.png "代码示例")</td><td><a href="M_Cyjb_TypeUtil_CloseDefinitionFrom">CloseDefinitionFrom</a></td><td>
沿着指定 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的继承链向上查找，直到找到当前泛型类型定义的封闭构造类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_FullName">FullName</a></td><td>
获取 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的完全限定名，包括 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的命名空间，但不包括程序集。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_GetEncompassedType">GetEncompassedType</a></td><td>
返回 *types* 中能够被其它所有类型包含的类型（可以隐式转换为其它所有类型）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_GetEncompassingType">GetEncompassingType</a></td><td>
返回 *types* 中能够包含其它所有类型的类型（可以从其它所有类型隐式转换而来）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_GetNonNullableType">GetNonNullableType</a></td><td>
返回与当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 对应的非可空类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")![代码示例](media/CodeExample.png "代码示例")</td><td><a href="M_Cyjb_TypeUtil_IsConvertFrom">IsConvertFrom</a></td><td>
确定当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的实例是否可以从 *fromType* 的实例类型转换得到。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_IsDelegate">IsDelegate</a></td><td>
检查当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 是否表示委托。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")![代码示例](media/CodeExample.png "代码示例")</td><td><a href="M_Cyjb_TypeUtil_IsExplicitFrom">IsExplicitFrom</a></td><td>
确定当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的实例是否可以从 *fromType* 的实例显式类型转换得到。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")![代码示例](media/CodeExample.png "代码示例")</td><td><a href="M_Cyjb_TypeUtil_IsImplicitFrom">IsImplicitFrom</a></td><td>
确定当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的实例是否可以从 *fromType* 的实例隐式类型转换得到。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_IsNullable">IsNullable</a></td><td>
确定当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 是否是可空类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_IsNumeric">IsNumeric</a></td><td>
返回当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 是否表示数字类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_IsSigned">IsSigned</a></td><td>
返回当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 是否表示有符号整数类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_IsUnsigned">IsUnsigned</a></td><td>
返回当前 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 是否表示无符号整数类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_PowerDelegate_1">PowerDelegate(Type, String, Type, BindingFlags)</a></td><td>
创建用于表示指定静态或实例成员的指定类型的委托。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_PowerDelegate">PowerDelegate(Type, String, Type, Object, BindingFlags)</a></td><td>
使用指定的第一个参数，创建用于表示指定静态或实例成员的指定类型的委托。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_PowerDelegate__1_1">PowerDelegate(TDelegate)(Type, String, BindingFlags)</a></td><td>
创建用于表示指定静态或实例成员的指定类型的委托。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_TypeUtil_PowerDelegate__1">PowerDelegate(TDelegate)(Type, String, Object, BindingFlags)</a></td><td>
使用指定的第一个参数，创建用于表示指定静态或实例成员的指定类型的委托。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")![代码示例](media/CodeExample.png "代码示例")</td><td><a href="M_Cyjb_TypeUtil_UniqueCloseDefinitionFrom">UniqueCloseDefinitionFrom</a></td><td>
沿着指定 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 的继承链向上查找，直到找到当前泛型类型定义的封闭构造类型。</td></tr></table>&nbsp;
<a href="#typeutil-方法">Back to Top</a>

## 参见


#### Reference
<a href="T_Cyjb_TypeUtil">TypeUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />