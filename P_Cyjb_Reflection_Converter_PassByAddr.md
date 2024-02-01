# Converter.PassByAddr 属性 
 

获取要转换的参数是否需要从值转换为其地址。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public bool PassByAddr { get; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />要转换的参数是否需要从值转换为其地址。

## Remarks
一般将参数从值转换为地址的方法，是使用 `stloc` 指令和 `ldloca` 指令。

## 参见


#### Reference
<a href="T_Cyjb_Reflection_Converter">Converter 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />