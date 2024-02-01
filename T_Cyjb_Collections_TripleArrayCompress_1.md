# TripleArrayCompress(*T*) 类
 

提供三数组压缩能力。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Collections_TripleArrayCompress_2">Cyjb.Collections.TripleArrayCompress</a>(*T*, *T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.TripleArrayCompress(T)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public class TripleArrayCompress<T> : TripleArrayCompress<T, T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>节点的类型。</dd></dl>&nbsp;
The TripleArrayCompress(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_TripleArrayCompress_1__ctor">TripleArrayCompress(T)</a></td><td>
使用表示无效的节点初始化 TripleArrayCompress(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#triplearraycompress(*t*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_TripleArrayCompress_2_Check">Check</a></td><td>
获取状态检查列表。
 (继承自 <a href="T_Cyjb_Collections_TripleArrayCompress_2">TripleArrayCompress(TCur, TNext)</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_TripleArrayCompress_2_Next">Next</a></td><td>
获取子节点列表。
 (继承自 <a href="T_Cyjb_Collections_TripleArrayCompress_2">TripleArrayCompress(TCur, TNext)</a>。)</td></tr></table>&nbsp;
<a href="#triplearraycompress(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_TripleArrayCompress_2_AddNode">AddNode</a></td><td>
添加指定的节点。
 (继承自 <a href="T_Cyjb_Collections_TripleArrayCompress_2">TripleArrayCompress(TCur, TNext)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#triplearraycompress(*t*)-类">Back to Top</a>

## Remarks

三数组压缩一般用于压缩存储树/图的子节点，通过将到子节点的转移压缩到 base + next + check 三个数组内，在保持性能基本不变的前提下充分利用转移间的空格来减少内存使用。 假设使用 `node[id]` 来表示 `id` 对应的子节点，使用三数组表示时，若 `base[node]` 在 `check` 范围内，且 `check[base[node] + id] == node`，那么 `node[id] = next[base[node] + id]`；否则不存在 `node[id]`。

要求子节点的 key 不能重复，且子节点的索引必须大于等于零。


## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />