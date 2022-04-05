# PowerBinder 方法
 

The <a href="T_Cyjb_Reflection_PowerBinder">PowerBinder</a> type exposes the following members.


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
<a href="#powerbinder-方法">Back to Top</a>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_PowerBinder">PowerBinder 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />