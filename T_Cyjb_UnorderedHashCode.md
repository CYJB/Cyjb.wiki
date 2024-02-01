# UnorderedHashCode 结构
 

表示无序的哈希代码。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public struct UnorderedHashCode
```

The UnorderedHashCode type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UnorderedHashCode__ctor">UnorderedHashCode</a></td><td>
初始化 UnorderedHashCode 结构的新实例。</td></tr></table>&nbsp;
<a href="#unorderedhashcode-结构">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UnorderedHashCode_Add__1">Add(T)(T)</a></td><td>
将指定值添加到无序哈希代码。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UnorderedHashCode_Add__1_1">Add(T)(T, IEqualityComparer(T))</a></td><td>
将指定值添加到无序哈希代码，指定提供哈希代码的方法。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UnorderedHashCode_Combine__1">Combine(T)</a></td><td>
返回指定集合的无序哈希代码。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UnorderedHashCode_Equals">Equals</a></td><td> **Obsolete. **
此方法不受支持，因此不应调用。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UnorderedHashCode_GetHashCode">GetHashCode</a></td><td> **Obsolete. **
此方法不受支持，因此不应调用。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_UnorderedHashCode_ToHashCode">ToHashCode</a></td><td>
返回计算得到的最终哈希代码。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank" rel="noopener noreferrer">ValueType</a>。)</td></tr></table>&nbsp;
<a href="#unorderedhashcode-结构">Back to Top</a>

## Remarks
与 <a href="https://docs.microsoft.com/dotnet/api/system.hashcode" target="_blank" rel="noopener noreferrer">HashCode</a> 类似，此请勿存储序列化 UnorderedHashCode 生成的哈希代码。

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />