# ValueList(*T*) 结构
 

**Note: This API is now obsolete.**

允许在栈上分配的列表，要求在不使用后主动调用 <a href="M_Cyjb_Collections_ValueList_1_Dispose">Dispose()</a> 方法回收空间。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public ref struct ValueList<T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>列表中的元素类型。</dd></dl>&nbsp;
The ValueList(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1__ctor">ValueList(T)(Int32)</a></td><td>
使用指定的初始容量初始化 ValueList(T) 结构的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1__ctor_1">ValueList(T)(Span(T))</a></td><td>
使用指定的初始缓冲区初始化 ValueList(T) 结构的新实例。</td></tr></table>&nbsp;
<a href="#valuelist(*t*)-结构">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ValueList_1_Capacity">Capacity</a></td><td>
获取当前列表的容量。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ValueList_1_Item">Item</a></td><td>
获取指定索引处元素的引用。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ValueList_1_Length">Length</a></td><td>
获取当前列表的长度。</td></tr></table>&nbsp;
<a href="#valuelist(*t*)-结构">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_Add">Add(ReadOnlySpan(T))</a></td><td>
将指定的多个元素添加到当前列表中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_Add_1">Add(T)</a></td><td>
将指定元素添加到当前列表中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_Add_2">Add(T, Int32)</a></td><td>
将指定元素重复多次添加到当前列表中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_AddSpan">AddSpan</a></td><td>
添加指定长度的元素，并返回相应的切片用于初始化。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_AsSpan">AsSpan()</a></td><td>
返回当前列表的切片。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_AsSpan_1">AsSpan(Int32)</a></td><td>
返回当前列表的切片。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_AsSpan_2">AsSpan(Int32, Int32)</a></td><td>
返回当前列表的切片。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_Clear">Clear</a></td><td>
从当前集合中移除所有元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_CopyTo">CopyTo</a></td><td>
将当前列表中的元素复制到目标 <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">Span(T)</a>。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_Dispose">Dispose</a></td><td>
释放需要回收的空间。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_EnsureCapacity">EnsureCapacity</a></td><td>
确保当前实例至少可以容纳指定容量的字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank" rel="noopener noreferrer">ValueType</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问当前列表的枚举器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank" rel="noopener noreferrer">ValueType</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_GetPinnableReference">GetPinnableReference</a></td><td>
返回对于可用于固定的 *T* 类型的对象的引用。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_Insert_1">Insert(Int32, T)</a></td><td>
将元素插入当前列表的指定索引处。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_Insert">Insert(Int32, ReadOnlySpan(T))</a></td><td>
将多个元素插入当前列表的指定索引处。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_Insert_2">Insert(Int32, T, Int32)</a></td><td>
将指定元素重复多次插入到当前列表的指定索引处。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_InsertSpan">InsertSpan</a></td><td>
在当前列表的指定索引处插入指定长度的元素，并返回相应的切片用于初始化。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_RemoveAt">RemoveAt</a></td><td>
移除当前列表中指定索引处的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_RemoveRange">RemoveRange</a></td><td>
移除当前列表中指定索引处的多个元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_ToArray">ToArray</a></td><td>
将当前列表的内容复制到新数组中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_ToString">ToString</a></td><td>
返回当前元素的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ValueType.ToString()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ValueList_1_TryCopyTo">TryCopyTo</a></td><td>
尝试将当前列表中的元素复制到目标 <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">Span(T)</a>，并返回已复制的元素个数。</td></tr></table>&nbsp;
<a href="#valuelist(*t*)-结构">Back to Top</a>

## Remarks
适合临时使用列表的场景，使用栈上分配的数组来避免内存回收；也支持利用 <a href="https://learn.microsoft.com/dotnet/api/system.buffers.arraypool-1" target="_blank" rel="noopener noreferrer">ArrayPool(T)</a> 自动扩容。

## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />