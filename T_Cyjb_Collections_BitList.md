# BitList 类
 

管理位值的压缩列表，该值表示为布尔值，其中 `true` 表示位是打开的 (1)，`false` 表示位是关闭的 (0)。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">Cyjb.Collections.ObjectModel.CollectionBase</a>(<a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_ListBase_1">Cyjb.Collections.ObjectModel.ListBase</a>(<a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.BitList<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public sealed class BitList : ListBase<bool>, 
	IEquatable<BitList>, ICollection, IEnumerable
```

The BitList type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList__ctor">BitList()</a></td><td>
初始化 BitList 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList__ctor_1">BitList(IEnumerable(Boolean))</a></td><td>
初始化 BitList 类的新实例，该实例包含从指定集合复制的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList__ctor_2">BitList(IEnumerable(Byte))</a></td><td>
初始化 BitList 类的新实例，该实例包含从指定集合复制的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList__ctor_3">BitList(IEnumerable(Int32))</a></td><td>
初始化 BitList 类的新实例，该实例包含从指定集合复制的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList__ctor_4">BitList(IEnumerable(UInt32))</a></td><td>
初始化 BitList 类的新实例，该实例包含从指定集合复制的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList__ctor_5">BitList(Int32)</a></td><td>
初始化 BitList 类的新实例，该实例可拥有指定的初始容量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList__ctor_6">BitList(Int32, Boolean)</a></td><td>
初始化 BitList 类的新实例，该实例包含指定数目的位值，并设定为指定的初始值。</td></tr></table>&nbsp;
<a href="#bitlist-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_BitList_Capacity">Capacity</a></td><td>
获取或设置 BitList 在不调整大小的情况下能够容纳的元素总数。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_BitList_Count">Count</a></td><td>
获取 BitList 中包含的元素数。
 (重写 <a href="P_Cyjb_Collections_ObjectModel_CollectionBase_1_Count">CollectionBase(T).Count</a>.)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_ListBase_1_Item">Item</a></td><td>
获取或设置指定索引处的元素。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ListBase_1">ListBase(T)</a>。)</td></tr></table>&nbsp;
<a href="#bitlist-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Add">Add</a></td><td>
将指定对象添加到当前集合中。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_AddRange">AddRange(IEnumerable(Boolean))</a></td><td>
将指定集合的元素添加到 BitList 的末尾。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_AddRange_1">AddRange(IEnumerable(Byte))</a></td><td>
将指定集合的元素添加到 BitList 的末尾。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_AddRange_2">AddRange(IEnumerable(Int32))</a></td><td>
将指定集合的元素添加到 BitList 的末尾。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_AddRange_3">AddRange(IEnumerable(UInt32))</a></td><td>
将指定集合的元素添加到 BitList 的末尾。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_AddRange_4">AddRange(Int32, Boolean)</a></td><td>
将指定长度的值添加到 BitList 的末尾。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_AllFalse">AllFalse</a></td><td>
判断当前列表中的值是否全为 `false`。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_AllTrue">AllTrue</a></td><td>
判断当前列表中的值是否全为 `true`。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_And">And</a></td><td>
对当前 BitList 中的元素和指定 BitList 中的相应元素执行按位“与”运算。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_Clear">Clear</a></td><td>
从 BitList 中移除所有元素。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Clear">CollectionBase(T).Clear()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_Contains">Contains</a></td><td>
确定当前列表是否包含指定对象。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ListBase_1">ListBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_CopyTo">CopyTo</a></td><td>
从特定的 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 索引处开始，将当前集合 的元素复制到一个 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 中。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_Equals">Equals(BitList)</a></td><td>
指示当前对象是否等于同一类型的另一个对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_Equals_1">Equals(Object)</a></td><td>
确定指定对象是否等于当前对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Object.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_Fill">Fill</a></td><td>
填充指定范围中的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_FillAll">FillAll</a></td><td>
将所有位填充为指定的值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_FindSpace">FindSpace</a></td><td>
寻找可以放入指定模式的最小空当索引，允许使用超出当前列表范围的空当。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问集合的枚举器。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_GetEnumerator">CollectionBase(T).GetEnumerator()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希代码。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">Object.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_IndexOf_1">IndexOf(Boolean)</a></td><td>
确定 BitList 中特定项的索引。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ListBase_1_IndexOf">ListBase(T).IndexOf(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_IndexOf">IndexOf(BitList, Int32)</a></td><td>
返回首个可以匹配指定模式的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_IndexOf_2">IndexOf(Boolean, Int32)</a></td><td>
确定 BitList 中特定项的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_Insert">Insert</a></td><td>
将元素插入当前列表的指定索引处。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ListBase_1">ListBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_InsertRange">InsertRange(Int32, IEnumerable(Boolean))</a></td><td>
将指定集合中的元素插入 BitList 的指定索引处。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_InsertRange_1">InsertRange(Int32, IEnumerable(Byte))</a></td><td>
将指定集合中的元素插入 BitList 的指定索引处。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_InsertRange_2">InsertRange(Int32, IEnumerable(Int32))</a></td><td>
将指定集合中的元素插入 BitList 的指定索引处。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_InsertRange_3">InsertRange(Int32, IEnumerable(UInt32))</a></td><td>
将指定集合中的元素插入 BitList 的指定索引处。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_InsertRange_4">InsertRange(Int32, Int32, Boolean)</a></td><td>
将指定长度的值插入 BitList 的指定索引处。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_LastIndexOf">LastIndexOf(Boolean)</a></td><td>
确定 BitList 中特定项最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_LastIndexOf_1">LastIndexOf(Boolean, Int32)</a></td><td>
确定 BitList 中特定项最后一次出现的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_LeftShift">LeftShift</a></td><td>
将当前 BitList 中的所有位值左移 *offset* 位。 这里的左移是向着索引增大的方向移动。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_Not">Not</a></td><td>
反转当前 BitList 中的所有位值，以便将设置为 `true` 的元素更改为 `false`； 将设置为 `false` 的元素更改为 `true`。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_Or">Or</a></td><td>
对当前 BitList 中的元素和指定 BitList 中的相应元素执行按位“或”运算。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_Remove">Remove</a></td><td>
从当前列表中移除特定对象的第一个匹配项。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ListBase_1">ListBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ListBase_1_RemoveAt">RemoveAt</a></td><td>
移除当前列表中指定索引处的元素。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ListBase_1">ListBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_RemoveRange">RemoveRange</a></td><td>
从 BitList 中移除指定范围的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_Resize">Resize</a></td><td>
将当前列表调整为指定的新大小。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_RightShift">RightShift</a></td><td>
将当前 BitList 中的所有位值右移 *offset* 位。 这里的右移是向着索引减小的方向移动。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_BitList_Xor">Xor</a></td><td>
对当前 BitList 中的元素和指定 BitList 中的相应元素执行按位“异或”运算。</td></tr></table>&nbsp;
<a href="#bitlist-类">Back to Top</a>

## Remarks

BitList 类采用位示图来保存布尔值，关于该数据结构的更多解释，请参见我的博文 <a href="https://www.cnblogs.com/cyjb/archive/p/BitList.html" target="_blank" rel="noopener noreferrer">《C# 位压缩列表》</a>。

由于位操作的复杂性，BitList 类的一些方法效率并不高，实际使用时需要做好相应的测试。


## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />

#### Other Resources
<a href="https://www.cnblogs.com/cyjb/archive/p/BitList.html" target="_blank" rel="noopener noreferrer">《C# 位压缩列表》</a><br />