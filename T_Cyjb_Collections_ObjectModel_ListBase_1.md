# ListBase(*T*) 类
 

为泛型列表提供基类。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">Cyjb.Collections.ObjectModel.CollectionBase</a>(*T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.ObjectModel.ListBase(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Collections_BitList">Cyjb.Collections.BitList</a><br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public abstract class ListBase<T> : CollectionBase<T>, 
	IList<T>, ICollection<T>, IEnumerable<T>, IEnumerable, IReadOnlyList<T>, 
	IReadOnlyCollection<T>, IList, ICollection

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>列表中的元素类型。</dd></dl>&nbsp;
The ListBase(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1__ctor">ListBase(T)</a></td><td>
初始化 ListBase(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#listbase(*t*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_CollectionBase_1_Count">Count</a></td><td>
获取当前集合包含的元素数。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_ListBase_1_Item">Item</a></td><td>
获取或设置指定索引处的元素。</td></tr></table>&nbsp;
<a href="#listbase(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Add">Add</a></td><td>
将指定对象添加到当前集合中。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_AddItem">AddItem</a></td><td>
将指定对象添加到当前集合中。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_AddItem">CollectionBase(T).AddItem(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Clear">Clear</a></td><td>
从当前集合中移除所有元素。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_Contains">Contains</a></td><td>
确定当前列表是否包含指定对象。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Contains">CollectionBase(T).Contains(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_CopyTo">CopyTo</a></td><td>
从特定的 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 索引处开始，将当前集合 的元素复制到一个 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 中。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问集合的枚举器。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_GetItemAt">GetItemAt</a></td><td>
返回指定索引处的元素。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_GetSyncRoot">GetSyncRoot</a></td><td>
获取一个可用于同步对当前集合的访问的对象。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_IndexOf">IndexOf</a></td><td>
确定当前列表中指定对象的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_Insert">Insert</a></td><td>
将元素插入当前列表的指定索引处。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_InsertItem">InsertItem</a></td><td>
将元素插入 ListBase(T) 的指定索引处。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_Remove">Remove</a></td><td>
从当前列表中移除特定对象的第一个匹配项。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Remove">CollectionBase(T).Remove(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_RemoveAt">RemoveAt</a></td><td>
移除当前列表中指定索引处的元素。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_RemoveItem">RemoveItem</a></td><td>
移除 ListBase(T) 的指定索引处的元素。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_SetItemAt">SetItemAt</a></td><td>
替换指定索引处的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#listbase(*t*)-类">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AddRange__1">AddRange(T)</a></td><td>
将指定集合的元素添加到当前集合中。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_AsReadOnly__1">AsReadOnly(T)()</a></td><td>已重载。 
返回当前列表的只读包装。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AsReadOnly__1">AsReadOnly(T)()</a></td><td>已重载。 
返回当前集合的只读包装。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_BinarySearch__1_1">BinarySearch(T)(T, IComparer(T))</a></td><td>已重载。 
在指定排序 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList(T)</a> 中搜索特定元素。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_BinarySearch__1">BinarySearch(T)(Int32, Int32, T, IComparer(T))</a></td><td>已重载。 
在排序 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList(T)</a> 的某个元素范围中搜索值。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_BinarySearch__2_1">BinarySearch(T, TResult)(TResult, Func(T, TResult), IComparer(TResult))</a></td><td>已重载。 
在整个排序 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList(T)</a> 中搜索特定元素。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_BinarySearch__2">BinarySearch(T, TResult)(Int32, Int32, TResult, Func(T, TResult), IComparer(TResult))</a></td><td>已重载。 
在排序 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList(T)</a> 的某个范围中搜索特定元素。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_InsertRange__1">InsertRange(T)</a></td><td>
将指定集合的元素插入到当前列表的指定索引处。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_EnumerableUtil_IsDistinct__1">IsDistinct(T)</a></td><td>
判断序列中是否不包含重复元素。
 (由 <a href="T_Cyjb_Collections_EnumerableUtil">EnumerableUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_NextPermutation__1">NextPermutation(T)</a></td><td>
将当前列表中的元素变换为下一排列。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_PrevPermutation__1">PrevPermutation(T)</a></td><td>
将当前列表中的元素变换为上一排列。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_Reverse__1">Reverse(T)()</a></td><td>已重载。 
翻转指定的列表。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_Reverse__1_1">Reverse(T)(Int32, Int32)</a></td><td>已重载。 
翻转指定列表的指定部分。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_ListUtil_Suffle__1">Suffle(T)</a></td><td>
随机打乱当前列表中元素的顺序。
 (由 <a href="T_Cyjb_Collections_ListUtil">ListUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#listbase(*t*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />