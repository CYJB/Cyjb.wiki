# TypeUtil 类
 

提供 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 类的扩展方法。

提供 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> 类创建委托的扩展方法。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.TypeUtil<br />
**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.10

## 语法

**C#**<br />
``` C#
public static class TypeUtil
```

The TypeUtil type exposes the following members.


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
<a href="#typeutil-类">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_TypeUtil_ConstructorName">ConstructorName</a></td><td>
类型的构造函数方法名称。</td></tr></table>&nbsp;
<a href="#typeutil-类">Back to Top</a>

## Remarks

TypeUtil 类提供的 `PowerDelegate` 方法，其的用法与 `Delegate.CreateDelegate` 类似， 功能却大大丰富，几乎可以只依靠委托类型、反射类型和成员名称构造出任何需要的委托。

关于对反射创建委托的效率问题，以及该类的实现原理，可以参见我的博文 <a href="http://www.cnblogs.com/cyjb/archive/p/DelegateBuilder.html" target="_blank" rel="noopener noreferrer">《C# 反射的委托创建器》</a>。


## 示例
一下是一些简单的示例，很容易构造出需要的委托。 
```
class Program {
    public delegate void MyDelegate(params int[] args);
    public static void TestMethod(int value) { }
    public void TestMethod(uint value) { }
    public static void TestMethod{T}(params T[] arg) { }
    static void Main(string[] args) {
        Type type = typeof(Program);
        Action<int> m1 = type.PowerDelegate<Action<int>>("TestMethod");
        m1(10);
        Program p = new Program();
        Action<Program, uint> m2 = type.PowerDelegate<Action<Program, uint>>("TestMethod");
        m2(p, 10);
        Action<object, uint} m3 = type.PowerDelegate<Action<object, uint>>("TestMethod");
        m3(p, 10);
        Action<uint} m4 = type.PowerDelegate<Action<uint>>("TestMethod", p);
        m4(10);
        MyDelegate m5 = type.PowerDelegate<MyDelegate>("TestMethod");
        m5(0, 1, 2);
    }
}
```


## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/DelegateBuilder.html" target="_blank" rel="noopener noreferrer">《C# 反射的委托创建器》</a><br />