# IConverterProvider.OriginType 属性 
 

获取类型转换器的源类型，与该类型相关的类型转换会查找当前提供者。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
Type OriginType { get; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a><br />类型转换器的源类型。

## Remarks
返回值不能为 `null`，且不能为 `void` 类型。

## 参见


#### Reference
<a href="T_Cyjb_IConverterProvider">IConverterProvider 接口</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />