# MethodInfoUtil 类
 

提供 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a> 及其子类的扩展方法。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Reflection.MethodInfoUtil<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static class MethodInfoUtil
```

The MethodInfoUtil type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_MethodInfoUtil_GenericArgumentsInferences">GenericArgumentsInferences(MethodBase, Type[])</a></td><td>
根据给定的方法实参类型数组推断泛型方法的泛型类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_MethodInfoUtil_GenericArgumentsInferences_1">GenericArgumentsInferences(MethodBase, Type[], MethodArgumentsOption)</a></td><td>
根据给定的方法实参类型数组推断泛型方法的泛型类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_MethodInfoUtil_GetParameterTypesWithReturn">GetParameterTypesWithReturn</a></td><td>
返回当前方法的参数类型列表，使用最后一个类型表示返回值类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_MethodInfoUtil_MakeGenericMethodFromArgumentTypes">MakeGenericMethodFromArgumentTypes(MethodInfo, Type[])</a></td><td>
根据实参参数类型推断当前泛型方法定义的类型参数，并返回表示结果封闭构造方法的 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a> 对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_MethodInfoUtil_MakeGenericMethodFromArgumentTypes_1">MakeGenericMethodFromArgumentTypes(MethodInfo, Type[], MethodArgumentsOption)</a></td><td>
根据实参参数类型推断当前泛型方法定义的类型参数，并返回表示结果封闭构造方法的 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a> 对象。</td></tr></table>&nbsp;
<a href="#methodinfoutil-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />