# IConverterProvider 接口
 

类型转换器的提供者，可以根据输入输出类型生成类型转换器。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public interface IConverterProvider
```

The IConverterProvider type exposes the following members.


## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a></td><td>
获取类型转换器的源类型，与该类型相关的类型转换会查找当前提供者。</td></tr></table>&nbsp;
<a href="#iconverterprovider-接口">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_IConverterProvider_GetConverterFrom">GetConverterFrom</a></td><td>
返回将对象从 *inputType* 类型转换为 <a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a> 类型的类型转换器。 要求类型转换器是静态方法，不能是实例方法。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_IConverterProvider_GetConverterTo">GetConverterTo</a></td><td>
返回将对象从 <a href="P_Cyjb_IConverterProvider_OriginType">OriginType</a> 类型转换为 *outputType* 类型的类型转换器。 要求类型转换器是静态方法，不能是实例方法。</td></tr></table>&nbsp;
<a href="#iconverterprovider-接口">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />