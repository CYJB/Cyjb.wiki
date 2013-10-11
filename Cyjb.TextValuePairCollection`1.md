# TextValuePairCollection&lt;TValue&gt; 类 #

表示文本-值对的集合。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;**System.Collections.ObjectModel.Collection**<[TextValuePair](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1)<[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1)>>
 - &nbsp;&nbsp;&nbsp;&nbsp;**System.ComponentModel.BindingList**<[TextValuePair](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1)<[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1)>>
 - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.TextValuePairCollection](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1)<[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1)>

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Serializable]
	public class TextValuePairCollection<TValue> : BindingList<TextValuePair<TValue>>, 
		IList<TextValuePair<TValue>>, ICollection<TextValuePair<TValue>>, 
		IEnumerable<TextValuePair<TValue>>, IEnumerable, IList, ICollection, 
		IReadOnlyList<TextValuePair<TValue>>, 
		IReadOnlyCollection<TextValuePair<TValue>>, IBindingList, ICancelAddNew, 
		IRaiseItemChangedEvents

**类型参数**

TValue : 值的数据类型。

**TextValuePairCollection&lt;TValue&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[TextValuePairCollection&lt;TValue&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1..ctor)
&nbsp; 
初始化 [TextValuePairCollection&lt;TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**AllowEdit**
&nbsp; 
获取或设置一个值，该值指示该列表中的项是否可以编辑。
（继承自 **BindingList&lt;T&gt;**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**AllowNew**
&nbsp; 
获取或设置一个值，该值指示是否可以使用 **AddNew** 方法向列表中添加项。
（继承自 **BindingList&lt;T&gt;**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**AllowRemove**
&nbsp; 
获取或设置一个值，该值指示是否可以从集合中移除项。
（继承自 **BindingList&lt;T&gt;**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**Count**
&nbsp; 
获取 **Collection&lt;T&gt;** 中实际包含的元素数。
（继承自 **Collection&lt;T&gt;**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**IsSortedCore**
&nbsp; 
获取一个值，指示列表是否已排序。
（继承自 **BindingList&lt;T&gt;**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**Item**
&nbsp; 
获取或设置指定索引处的元素。
（继承自 **Collection&lt;T&gt;**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**Items**
&nbsp; 
获取 **Collection&lt;T&gt;** 周围的 **IList&lt;T&gt;** 包装。
（继承自 **Collection&lt;T&gt;**）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
**RaiseListChangedEvents**
&nbsp; 
获取或设置一个值，该值指示在列表中添加或移除项时是否会引发 **ListChanged** 事件。
（继承自 **BindingList&lt;T&gt;**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**SortDirectionCore**
&nbsp; 
获取列表的排序方向。
（继承自 **BindingList&lt;T&gt;**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**SortPropertyCore**
&nbsp; 
如果在派生类中实现了排序，则获取用于对列表排序的属性说明符；否则返回 null。
（继承自 **BindingList&lt;T&gt;**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**SupportsChangeNotificationCore**
&nbsp; 
获取一个值，该值指示是否启用 **ListChanged** 事件。
（继承自 **BindingList&lt;T&gt;**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[SupportsSearchingCore](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1.SupportsSearchingCore)
&nbsp; 
获取一个值，该值指示列表是否支持搜索。
（重写 **BindingList&lt;T&gt;.SupportsSearchingCore**）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
**SupportsSortingCore**
&nbsp; 
获取一个值，该值指示列表是否支持排序。
（继承自 **BindingList&lt;T&gt;**）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Add(TextValuePair&lt;TValue&gt;)**
&nbsp; 
将对象添加到 **Collection&lt;T&gt;** 的结尾处。
（继承自 **Collection&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add(string, TValue)](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1.Add_String,TValue)
&nbsp; 
将指定的文本和值添加到集合中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**AddNew**
&nbsp; 
将新项添加到集合中。
（继承自 **BindingList&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**AddNewCore**
&nbsp; 
将新项添加到集合末尾。
（继承自 **BindingList&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**ApplySortCore**
&nbsp; 
如果已在派生类中重写，则对项进行排序；否则将引发 **NotSupportedException**。
（继承自 **BindingList&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CancelNew**
&nbsp; 
丢弃挂起的新项。
（继承自 **BindingList&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Clear**
&nbsp; 
从 **Collection&lt;T&gt;** 中移除所有元素。
（继承自 **Collection&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**ClearItems**
&nbsp; 
移除集合中的所有元素。
（继承自 **BindingList&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Contains**
&nbsp; 
确定某元素是否在 **Collection&lt;T&gt;** 中。
（继承自 **Collection&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**CopyTo**
&nbsp; 
从目标数组的指定索引处开始将整个 **Collection&lt;T&gt;** 复制到兼容的一维 **Array**。
（继承自 **Collection&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**EndNew**
&nbsp; 
向集合提交挂起的新项。
（继承自 **BindingList&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals**
&nbsp; 
确定指定的 **Object** 是否等于当前的 **Object**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Finalize**
&nbsp; 
允许 **Object** 在“垃圾回收”回收 **Object** 之前尝试释放资源并执行其他清理操作。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[FindCore](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1.FindCore)
&nbsp; 
使用指定值搜索具有指定属性说明符的项的索引。
（重写 **BindingList&lt;T&gt;.FindCore(PropertyDescriptor, object)**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetEnumerator**
&nbsp; 
返回循环访问 **Collection&lt;T&gt;** 的枚举数。
（继承自 **Collection&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 **Type**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**IndexOf(TextValuePair&lt;TValue&gt;)**
&nbsp; 
搜索指定的对象，并返回整个 **Collection&lt;T&gt;** 中第一个匹配项的从零开始的索引。
（继承自 **Collection&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IndexOf(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1.IndexOf_String)
&nbsp; 
返回指定文本在集合中的索引。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Insert**
&nbsp; 
将元素插入 **Collection&lt;T&gt;** 的指定索引处。
（继承自 **Collection&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**InsertItem**
&nbsp; 
将指定的项插入到列表中的指定索引位置。
（继承自 **BindingList&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 **Object** 的浅表副本。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**OnAddingNew**
&nbsp; 
引发 **AddingNew** 事件。
（继承自 **BindingList&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**OnListChanged**
&nbsp; 
引发 **ListChanged** 事件。
（继承自 **BindingList&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Remove**
&nbsp; 
从 **Collection&lt;T&gt;** 中移除特定对象的第一个匹配项。
（继承自 **Collection&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**RemoveAt**
&nbsp; 
移除 **Collection&lt;T&gt;** 的指定索引处的元素。
（继承自 **Collection&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**RemoveItem**
&nbsp; 
移除指定索引处的项。
（继承自 **BindingList&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**RemoveSortCore**
&nbsp; 
如果在派生类中实现排序，则移除通过 **ApplySortCore** 应用的任何排序；否则将引发 **NotSupportedException**。
（继承自 **BindingList&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ResetBindings**
&nbsp; 
引发 **Reset** 类型的 **ListChanged** 事件。
（继承自 **BindingList&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ResetItem**
&nbsp; 
为位于指定位置的项引发类型为 **ItemChanged** 的 **ListChanged** 事件。
（继承自 **BindingList&lt;T&gt;**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**SetItem**
&nbsp; 
使用指定项替换指定索引处的项。
（继承自 **BindingList&lt;T&gt;**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ToString**
&nbsp; 
返回表示当前 **Object** 的 **String**。
（继承自 **Object**）

## 事件 ##

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
**AddingNew**
&nbsp; 
在将项添加到该列表之前发生。
（继承自 **BindingList&lt;T&gt;**）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
**ListChanged**
&nbsp; 
当列表或列表中的项更改时发生。
（继承自 **BindingList&lt;T&gt;**）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**ICollection.CopyTo**
&nbsp; 
从特定的 **Array** 索引处开始，将 **ICollection** 的元素复制到一个 **Array** 中。
（继承自 **Collection&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IEnumerable.GetEnumerator**
&nbsp; 
返回一个循环访问集合的枚举数。
（继承自 **Collection&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IList.Add**
&nbsp; 
将某项添加到 **IList** 中。
（继承自 **Collection&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IList.Contains**
&nbsp; 
确定 **IList** 是否包含特定值。
（继承自 **Collection&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IList.IndexOf**
&nbsp; 
确定 **IList** 中特定项的索引。
（继承自 **Collection&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IList.Insert**
&nbsp; 
将某项插入 **IList** 中指定的索引处。
（继承自 **Collection&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IList.Remove**
&nbsp; 
从 **IList** 中移除特定对象的第一个匹配项。
（继承自 **Collection&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IBindingList.AddIndex**
&nbsp; 
For a description of this member, see **AddIndex**.
（继承自 **BindingList&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IBindingList.AddNew**
&nbsp; 
将新项添加到列表。有关更多信息，请参见 **AddNew**。
（继承自 **BindingList&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IBindingList.ApplySort**
&nbsp; 
根据 **PropertyDescriptor** 和 **ListSortDirection** 对列表进行排序。有关此成员的完整说明，请参见 **ApplySort**。
（继承自 **BindingList&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IBindingList.Find**
&nbsp; 
有关此成员的说明，请参见 **Find**。
（继承自 **BindingList&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IBindingList.RemoveIndex**
&nbsp; 
有关此成员的说明，请参见 **RemoveIndex**。
（继承自 **BindingList&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IBindingList.RemoveSort**
&nbsp; 
有关此成员的说明，请参见 **RemoveSort**
（继承自 **BindingList&lt;T&gt;**）

## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
