# PowerBinder.ReorderArgumentArray 方法 
 

从 <a href="M_Cyjb_Reflection_PowerBinder_BindToMethod">BindToMethod(BindingFlags, MethodBase[], Object[], ParameterModifier[], CultureInfo, String[], Object)</a> 返回后，将 *args* 参数还原为从 <a href="M_Cyjb_Reflection_PowerBinder_BindToMethod">BindToMethod(BindingFlags, MethodBase[], Object[], ParameterModifier[], CultureInfo, String[], Object)</a> 传入时的状态。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public override void ReorderArgumentArray(
	ref Object?[]? args,
	Object state
)
```


#### 参数
&nbsp;<dl><dt>args</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a>[]<br />传入的实参。参数的类型和值都可更改。</dd><dt>state</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />联编程序提供的对象，用于跟踪参数的重新排序。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_PowerBinder">PowerBinder 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />