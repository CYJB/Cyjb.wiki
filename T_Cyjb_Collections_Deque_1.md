# Deque(*T*) 类
 

表示同一任意类型的实例的大小可变的双端队列，并允许使用索引访问队列中的元素。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1">Cyjb.Collections.ObjectModel.ReadOnlyCollectionBase</a>(*T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.Deque(T)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public class Deque<T> : ReadOnlyCollectionBase<T>, IReadOnlyList<T>, 
	IEnumerable<T>, IEnumerable, IReadOnlyCollection<T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>指定队列中的元素的类型。</dd></dl>&nbsp;
The Deque(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1__ctor">Deque(T)()</a></td><td>
初始化 Deque(T) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1__ctor_1">Deque(T)(IEnumerable(T))</a></td><td>
使用指定集合的元素初始化 Deque(T) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1__ctor_2">Deque(T)(Int32)</a></td><td>
使用指定的初始容量初始化 Deque(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#deque(*t*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_Deque_1_Count">Count</a></td><td>
获取当前集合包含的元素数。
 (重写 <a href="P_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_Count">ReadOnlyCollectionBase(T).Count</a>.)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_Deque_1_Item">Item(Index)</a></td><td>
获取或设置队列距指定偏移处的元素。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_Deque_1_Item_1">Item(Int32)</a></td><td>
获取或设置队列距指定偏移处的元素。</td></tr></table>&nbsp;
<a href="#deque(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_Clear">Clear</a></td><td>
从当前集合中移除所有元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_Contains">Contains</a></td><td>
确定当前集合是否包含指定对象。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_Contains">ReadOnlyCollectionBase(T).Contains(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_CopyTo">CopyTo</a></td><td>
从特定的 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 索引处开始，将当前集合 的元素复制到一个 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 中。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_CopyTo">ReadOnlyCollectionBase(T).CopyTo(T[], Int32)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_EnsureCapacity">EnsureCapacity</a></td><td>
确保队列至少具有指定容量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问集合的枚举器。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_GetEnumerator">ReadOnlyCollectionBase(T).GetEnumerator()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_GetSyncRoot">GetSyncRoot</a></td><td>
获取一个可用于同步对当前集合的访问的对象。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1">ReadOnlyCollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_PeekBack">PeekBack</a></td><td>
返回队列末尾处的元素，但不将其移除。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_PeekFront">PeekFront</a></td><td>
返回队列开始处的元素，但不将其移除。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_PopBack">PopBack()</a></td><td>
删除并返回队列末尾处的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_PopBack_1">PopBack(Int32)</a></td><td>
删除队列末尾处指定个数的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_PopFront">PopFront()</a></td><td>
删除并返回队列开始处的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_PopFront_1">PopFront(Int32)</a></td><td>
删除队列开始处指定个数的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_PushBack">PushBack</a></td><td>
将指定元素添加到队列的末尾。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_PushFront">PushFront</a></td><td>
将指定元素添加到队列的开始。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_ToArray">ToArray</a></td><td>
将队列的元素复制到新数组中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_TrimExcess">TrimExcess</a></td><td>
如果元素数小于当前容量的 90%，将容量设置为队列中的实际元素数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_TryPeekBack">TryPeekBack</a></td><td>
尝试返回队列末尾处的元素，但不将其移除。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_TryPeekFront">TryPeekFront</a></td><td>
尝试返回队列开始处的元素，但不将其移除。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_TryPopBack">TryPopBack</a></td><td>
尝试删除并返回队列末尾处的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_Deque_1_TryPopFront">TryPopFront</a></td><td>
尝试删除并返回队列开始处的元素。</td></tr></table>&nbsp;
<a href="#deque(*t*)-类">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_EnumerableUtil_IsDistinct__1">IsDistinct(T)</a></td><td>
判断序列中是否不包含重复元素。
 (由 <a href="T_Cyjb_Collections_EnumerableUtil">EnumerableUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#deque(*t*)-类">Back to Top</a>

## Remarks
使用循环数组实现。

## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />