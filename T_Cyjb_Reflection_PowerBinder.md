# PowerBinder 类
 

从候选者列表中选择一个成员，并执行实参类型到形参类型的类型转换。 在选择时，支持对泛型方法进行选择，并允许进行强制类型转换。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder" target="_blank" rel="noopener noreferrer">System.Reflection.Binder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Reflection.PowerBinder<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class PowerBinder : Binder
```

The PowerBinder type exposes the following members.


## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")![静态成员](media/static.gif "静态成员")</td><td><a href="P_Cyjb_Reflection_PowerBinder_Default">Default</a></td><td>
获取默认的 PowerBinder 实例。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")![静态成员](media/static.gif "静态成员")</td><td><a href="P_Cyjb_Reflection_PowerBinder_Explicit">Explicit</a></td><td>
获取可以进行显式类型转换的 PowerBinder 实例。</td></tr></table>&nbsp;
<a href="#powerbinder-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Reflection_PowerBinder_BindToField">BindToField</a></td><td>
基于指定的判据，从给定的字段集中选择一个字段。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder.bindtofield#system-reflection-binder-bindtofield(system-reflection-bindingflags-system-reflection-fieldinfo()-system-object-system-globalization-cultureinfo)" target="_blank" rel="noopener noreferrer">Binder.BindToField(BindingFlags, FieldInfo[], Object, CultureInfo)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Reflection_PowerBinder_BindToMethod">BindToMethod</a></td><td>
基于提供的参数，从给定的方法集中选择要调用的方法。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder.bindtomethod#system-reflection-binder-bindtomethod(system-reflection-bindingflags-system-reflection-methodbase()-system-object()@-system-reflection-parametermodifier()-system-globalization-cultureinfo-system-string()-system-object@)" target="_blank" rel="noopener noreferrer">Binder.BindToMethod(BindingFlags, MethodBase[], Object[], ParameterModifier[], CultureInfo, String[], Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Reflection_PowerBinder_ChangeType">ChangeType</a></td><td>
将给定 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a> 的类型更改为给定 <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a>。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder.changetype#system-reflection-binder-changetype(system-object-system-type-system-globalization-cultureinfo)" target="_blank" rel="noopener noreferrer">Binder.ChangeType(Object, Type, CultureInfo)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Reflection_PowerBinder_ReorderArgumentArray">ReorderArgumentArray</a></td><td>
从 <a href="M_Cyjb_Reflection_PowerBinder_BindToMethod">BindToMethod(BindingFlags, MethodBase[], Object[], ParameterModifier[], CultureInfo, String[], Object)</a> 返回后，将 *args* 参数还原为从 <a href="M_Cyjb_Reflection_PowerBinder_BindToMethod">BindToMethod(BindingFlags, MethodBase[], Object[], ParameterModifier[], CultureInfo, String[], Object)</a> 传入时的状态。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder.reorderargumentarray#system-reflection-binder-reorderargumentarray(system-object()@-system-object)" target="_blank" rel="noopener noreferrer">Binder.ReorderArgumentArray(Object[], Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Reflection_PowerBinder_SelectMethod">SelectMethod</a></td><td>
基于参数类型，从给定的方法集中选择一个方法。 允许通过指定 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">OptionalParamBinding</a> 来匹配可选参数。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder.selectmethod#system-reflection-binder-selectmethod(system-reflection-bindingflags-system-reflection-methodbase()-system-type()-system-reflection-parametermodifier())" target="_blank" rel="noopener noreferrer">Binder.SelectMethod(BindingFlags, MethodBase[], Type[], ParameterModifier[])</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Reflection_PowerBinder_SelectProperty">SelectProperty</a></td><td>
基于参数类型，从给定的属性集中选择一个属性。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder.selectproperty#system-reflection-binder-selectproperty(system-reflection-bindingflags-system-reflection-propertyinfo()-system-type-system-type()-system-reflection-parametermodifier())" target="_blank" rel="noopener noreferrer">Binder.SelectProperty(BindingFlags, PropertyInfo[], Type, Type[], ParameterModifier[])</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#powerbinder-类">Back to Top</a>

## Remarks

PowerBinder 类是对 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder" target="_blank" rel="noopener noreferrer">Binder</a> 类的扩展， 支持泛型方法和强制类型转换，可以有效的扩展反射得到类型成员的过程。

关于 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.binder" target="_blank" rel="noopener noreferrer">Binder</a> 类的原理，以及 PowerBinder 类的实现，可以参见我的博文 <a href="http://www.cnblogs.com/cyjb/archive/p/PowerBinder.html" target="_blank" rel="noopener noreferrer">
            《C# 使用 Binder 类自定义反射》</a>。

关于进行泛型类型推断的原理，可以参考我的博文 <a href="http://www.cnblogs.com/cyjb/archive/p/GenericArgumentsInferences.html" target="_blank" rel="noopener noreferrer">
            《C# 泛型方法的类型推断》</a>。


## 示例
下面的例子演示了 PowerBinder 对泛型方法和强制类型转换的支持。 
```
class TestClass {
    public static void TestMethod(int value) { }
    public static void TestMethod2<T>(T value) { }
}
Type outputType = typeof(TestClass);
Console.WriteLine(outputType.GetMethod("TestMethod", new Type[] { typeof(long) }));
Console.WriteLine(outputType.GetMethod("TestMethod", BindingFlags.Static | BindingFlags.Public, 
    PowerBinder.CastBinder, new Type[] { typeof(long) }, null));
Console.WriteLine(outputType.GetMethod("TestMethod2", new Type[] { typeof(string) }));
Console.WriteLine(outputType.GetMethod("TestMethod2", BindingFlags.Static | BindingFlags.Public, 
    PowerBinder.DefaultBinder, new Type[] { typeof(string) }, null));
```


## 参见


#### Reference
<a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/PowerBinder.html" target="_blank" rel="noopener noreferrer">
            《C# 使用 Binder 类自定义反射》</a><br /><a href="http://www.cnblogs.com/cyjb/archive/p/GenericArgumentsInferences.html" target="_blank" rel="noopener noreferrer">
            《C# 泛型方法的类型推断》</a><br />