# MersenneTwister 类
 

MersenneTwister 伪随机数发生器，同一种子总是会生成相同的伪随机序列。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.random" target="_blank" rel="noopener noreferrer">System.Random</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.MersenneTwister<br />
**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public sealed class MersenneTwister : Random
```

The MersenneTwister type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister__ctor">MersenneTwister()</a></td><td>
使用默认种子值初始化 MersenneTwister 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister__ctor_1">MersenneTwister(Int32)</a></td><td>
使用指定的种子值初始化 MersenneTwister 类的新实例。</td></tr></table>&nbsp;
<a href="#mersennetwister-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_Next">Next()</a></td><td>
返回一个非负随机整数。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.random.next#system-random-next" target="_blank" rel="noopener noreferrer">Random.Next()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_Next_1">Next(Int32)</a></td><td>
返回一个小于所指定最大值的非负随机整数。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.random.next#system-random-next(system-int32)" target="_blank" rel="noopener noreferrer">Random.Next(Int32)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_Next_2">Next(Int32, Int32)</a></td><td>
返回在指定范围内的任意整数。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.random.next#system-random-next(system-int32-system-int32)" target="_blank" rel="noopener noreferrer">Random.Next(Int32, Int32)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_NextBytes">NextBytes(Byte[])</a></td><td>
用随机数填充指定字节数组的元素。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.random.nextbytes#system-random-nextbytes(system-byte())" target="_blank" rel="noopener noreferrer">Random.NextBytes(Byte[])</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_NextBytes_1">NextBytes(Span(Byte))</a></td><td>
用随机数填充指定字节范围的元素。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.random.nextbytes#system-random-nextbytes(system-span((system-byte)))" target="_blank" rel="noopener noreferrer">Random.NextBytes(Span(Byte))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_NextDouble">NextDouble</a></td><td>
返回一个大于或等于 `0.0` 且小于 `1.0` 的随机浮点数。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.random.nextdouble#system-random-nextdouble" target="_blank" rel="noopener noreferrer">Random.NextDouble()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_NextInt64">NextInt64()</a></td><td>
返回一个非负随机整数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_NextInt64_1">NextInt64(Int64)</a></td><td>
返回一个小于所指定最大值的非负随机整数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_NextInt64_2">NextInt64(Int64, Int64)</a></td><td>
返回在指定范围内的随机整数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_MersenneTwister_NextSingle">NextSingle</a></td><td>
返回一个大于或等于 `0.0` 且小于 `1.0` 的随机浮点数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#mersennetwister-类">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_RandomUtil_Choose__1">Choose(T)</a></td><td>
随机返回数组的某一项。
 (由 <a href="T_Cyjb_RandomUtil">RandomUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_RandomUtil_NextBoolean">NextBoolean()</a></td><td>已重载。 
返回平均概率的随机布尔值。
 (由 <a href="T_Cyjb_RandomUtil">RandomUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_RandomUtil_NextBoolean_1">NextBoolean(Double)</a></td><td>已重载。 
返回指定概率的随机布尔值。
 (由 <a href="T_Cyjb_RandomUtil">RandomUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#mersennetwister-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />