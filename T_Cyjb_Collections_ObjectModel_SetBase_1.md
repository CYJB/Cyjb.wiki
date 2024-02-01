# SetBase(*T*) 类
 

为泛型集合提供基类。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">Cyjb.Collections.ObjectModel.CollectionBase</a>(*T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.ObjectModel.SetBase(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Collections_CharSet">Cyjb.Collections.CharSet</a><br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public abstract class SetBase<T> : CollectionBase<T>, 
	ISet<T>, ICollection<T>, IEnumerable<T>, IEnumerable, IReadOnlySet<T>, 
	IReadOnlyCollection<T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>集合中的元素类型。</dd></dl>&nbsp;
The SetBase(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1__ctor">SetBase(T)</a></td><td>
初始化 SetBase(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#setbase(*t*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_CollectionBase_1_Count">Count</a></td><td>
获取当前集合包含的元素数。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr></table>&nbsp;
<a href="#setbase(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_Add">Add</a></td><td>
向当前集合内添加元素，并返回一个指示是否已成功添加元素的值。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_AddItem">AddItem</a></td><td>
将指定对象添加到当前集合中。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_AddItem">CollectionBase(T).AddItem(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Clear">Clear</a></td><td>
从当前集合中移除所有元素。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Contains">Contains</a></td><td>
确定当前集合是否包含指定对象。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_CopyTo">CopyTo</a></td><td>
从特定的 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 索引处开始，将当前集合 的元素复制到一个 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 中。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_CountElements">CountElements</a></td><td>
确定当前集与指定集合相比，相同的和未包含的元素数目。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_ExceptWith">ExceptWith</a></td><td>
从当前集合内移除指定集合中的所有元素。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问集合的枚举器。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_GetSyncRoot">GetSyncRoot</a></td><td>
获取一个可用于同步对当前集合的访问的对象。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IntersectWith">IntersectWith</a></td><td>
修改当前集合，使当前集合仅包含指定集合中也存在的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IsProperSubsetOf">IsProperSubsetOf</a></td><td>
确定当前集合是否为指定集合的真子集合。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IsProperSupersetOf">IsProperSupersetOf</a></td><td>
确定当前集合是否为指定集合的真超集合。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IsSubsetOf">IsSubsetOf</a></td><td>
确定当前集合是否为指定集合的子集合。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IsSupersetOf">IsSupersetOf</a></td><td>
确定当前集合是否为指定集合的超集合。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_Overlaps">Overlaps</a></td><td>
确定当前集合是否与指定的集合重叠。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Remove">Remove</a></td><td>
从当前集合中移除特定对象的第一个匹配项。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_SetEquals">SetEquals</a></td><td>
确定当前集合与指定的集合中是否包含相同的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_SymmetricExceptWith">SymmetricExceptWith</a></td><td>
修改当前集合，使该集合仅包含当前集合或指定集合中存在的元素（但不可包含两者共有的元素）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_SetBase_1_UnionWith">UnionWith</a></td><td>
修改当前集合，使该集合包含当前集合和指定集合中同时存在的所有元素。</td></tr></table>&nbsp;
<a href="#setbase(*t*)-类">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AddRange__1">AddRange(T)</a></td><td>
将指定集合的元素添加到当前集合中。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_SetUtil_AsReadOnly__1">AsReadOnly(T)()</a></td><td>已重载。 
返回当前集合的只读包装。
 (由 <a href="T_Cyjb_Collections_SetUtil">SetUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AsReadOnly__1">AsReadOnly(T)()</a></td><td>已重载。 
返回当前集合的只读包装。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_EnumerableUtil_IsDistinct__1">IsDistinct(T)</a></td><td>
判断序列中是否不包含重复元素。
 (由 <a href="T_Cyjb_Collections_EnumerableUtil">EnumerableUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#setbase(*t*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />