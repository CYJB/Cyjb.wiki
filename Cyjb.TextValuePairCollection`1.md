# TextValuePairCollection&lt;TValue&gt; 类 #

表示文本-值对的集合。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.Collections.ObjectModel.Collection](http://msdn2.microsoft.com/zh-CN/library/ms132397)<[TextValuePair](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1)<[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1)>>
 - &nbsp;&nbsp;&nbsp;&nbsp;[System.ComponentModel.BindingList](http://msdn2.microsoft.com/zh-CN/library/ms132679)<[TextValuePair](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePair`1)<[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1)>>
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
[AllowEdit](http://msdn2.microsoft.com/zh-CN/library/ms132723)
&nbsp; 
获取或设置一个值，该值指示该列表中的项是否可以编辑。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[AllowNew](http://msdn2.microsoft.com/zh-CN/library/ms132724)
&nbsp; 
获取或设置一个值，该值指示是否可以使用 [AddNew](http://msdn2.microsoft.com/zh-CN/library/ms132687) 方法向列表中添加项。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[AllowRemove](http://msdn2.microsoft.com/zh-CN/library/ms132725)
&nbsp; 
获取或设置一个值，该值指示是否可以从集合中移除项。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Count](http://msdn2.microsoft.com/zh-CN/library/ms132433)
&nbsp; 
获取 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 中实际包含的元素数。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[IsSortedCore](http://msdn2.microsoft.com/zh-CN/library/ms132727)
&nbsp; 
获取一个值，指示列表是否已排序。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Item](http://msdn2.microsoft.com/zh-CN/library/ms132434)
&nbsp; 
获取或设置指定索引处的元素。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Items](http://msdn2.microsoft.com/zh-CN/library/ms132435)
&nbsp; 
获取 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 周围的 [IList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/5y536ey6) 包装。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[RaiseListChangedEvents](http://msdn2.microsoft.com/zh-CN/library/ms132728)
&nbsp; 
获取或设置一个值，该值指示在列表中添加或移除项时是否会引发 [ListChanged](http://msdn2.microsoft.com/zh-CN/library/ms132742) 事件。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[SortDirectionCore](http://msdn2.microsoft.com/zh-CN/library/ms132730)
&nbsp; 
获取列表的排序方向。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[SortPropertyCore](http://msdn2.microsoft.com/zh-CN/library/ms132732)
&nbsp; 
如果在派生类中实现了排序，则获取用于对列表排序的属性说明符；否则返回 null。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[SupportsChangeNotificationCore](http://msdn2.microsoft.com/zh-CN/library/ms132734)
&nbsp; 
获取一个值，该值指示是否启用 [ListChanged](http://msdn2.microsoft.com/zh-CN/library/ms132742) 事件。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[SupportsSearchingCore](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1.SupportsSearchingCore)
&nbsp; 
获取一个值，该值指示列表是否支持搜索。
（重写 [BindingList&lt;T&gt;.SupportsSearchingCore](http://msdn2.microsoft.com/zh-CN/library/ms132736)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[SupportsSortingCore](http://msdn2.microsoft.com/zh-CN/library/ms132738)
&nbsp; 
获取一个值，该值指示列表是否支持排序。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add(TextValuePair&lt;TValue&gt;)](http://msdn2.microsoft.com/zh-CN/library/ms132404)
&nbsp; 
将对象添加到 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 的结尾处。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Add(string, TValue)](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1.Add_String,TValue)
&nbsp; 
将指定的文本和值添加到集合中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[AddNew](http://msdn2.microsoft.com/zh-CN/library/ms132687)
&nbsp; 
将新项添加到集合中。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[AddNewCore](http://msdn2.microsoft.com/zh-CN/library/ms132688)
&nbsp; 
将新项添加到集合末尾。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ApplySortCore](http://msdn2.microsoft.com/zh-CN/library/ms132690)
&nbsp; 
如果已在派生类中重写，则对项进行排序；否则将引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CancelNew](http://msdn2.microsoft.com/zh-CN/library/ms132691)
&nbsp; 
丢弃挂起的新项。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Clear](http://msdn2.microsoft.com/zh-CN/library/ms132405)
&nbsp; 
从 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 中移除所有元素。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[ClearItems](http://msdn2.microsoft.com/zh-CN/library/ms132692)
&nbsp; 
移除集合中的所有元素。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Contains](http://msdn2.microsoft.com/zh-CN/library/ms132407)
&nbsp; 
确定某元素是否在 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 中。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CopyTo](http://msdn2.microsoft.com/zh-CN/library/ms132408)
&nbsp; 
从目标数组的指定索引处开始将整个 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 复制到兼容的一维 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty)。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[EndNew](http://msdn2.microsoft.com/zh-CN/library/ms132693)
&nbsp; 
向集合提交挂起的新项。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[FindCore](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1.FindCore)
&nbsp; 
使用指定值搜索具有指定属性说明符的项的索引。
（重写 [BindingList&lt;T&gt;.FindCore(PropertyDescriptor, object)](http://msdn2.microsoft.com/zh-CN/library/ms132695)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetEnumerator](http://msdn2.microsoft.com/zh-CN/library/ms132409)
&nbsp; 
返回循环访问 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 的枚举数。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IndexOf(TextValuePair&lt;TValue&gt;)](http://msdn2.microsoft.com/zh-CN/library/ms132410)
&nbsp; 
搜索指定的对象，并返回整个 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 中第一个匹配项的从零开始的索引。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[IndexOf(string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1.IndexOf_String)
&nbsp; 
返回指定文本在集合中的索引。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Insert](http://msdn2.microsoft.com/zh-CN/library/ms132411)
&nbsp; 
将元素插入 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 的指定索引处。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[InsertItem](http://msdn2.microsoft.com/zh-CN/library/ms132696)
&nbsp; 
将指定的项插入到列表中的指定索引位置。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnAddingNew](http://msdn2.microsoft.com/zh-CN/library/ms132697)
&nbsp; 
引发 [AddingNew](http://msdn2.microsoft.com/zh-CN/library/ms132741) 事件。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnListChanged](http://msdn2.microsoft.com/zh-CN/library/ms132698)
&nbsp; 
引发 [ListChanged](http://msdn2.microsoft.com/zh-CN/library/ms132742) 事件。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Remove](http://msdn2.microsoft.com/zh-CN/library/ms132413)
&nbsp; 
从 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 中移除特定对象的第一个匹配项。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[RemoveAt](http://msdn2.microsoft.com/zh-CN/library/ms132414)
&nbsp; 
移除 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397) 的指定索引处的元素。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[RemoveItem](http://msdn2.microsoft.com/zh-CN/library/ms132699)
&nbsp; 
移除指定索引处的项。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[RemoveSortCore](http://msdn2.microsoft.com/zh-CN/library/ms132701)
&nbsp; 
如果在派生类中实现排序，则移除通过 [ApplySortCore](http://msdn2.microsoft.com/zh-CN/library/ms132690) 应用的任何排序；否则将引发 [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ResetBindings](http://msdn2.microsoft.com/zh-CN/library/ms132702)
&nbsp; 
引发 [Reset](http://msdn2.microsoft.com/zh-CN/library/bb459273) 类型的 [ListChanged](http://msdn2.microsoft.com/zh-CN/library/ms132742) 事件。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ResetItem](http://msdn2.microsoft.com/zh-CN/library/ms132703)
&nbsp; 
为位于指定位置的项引发类型为 [ItemChanged](http://msdn2.microsoft.com/zh-CN/library/bb496251) 的 [ListChanged](http://msdn2.microsoft.com/zh-CN/library/ms132742) 事件。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[SetItem](http://msdn2.microsoft.com/zh-CN/library/ms132704)
&nbsp; 
使用指定项替换指定索引处的项。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 事件 ##

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[AddingNew](http://msdn2.microsoft.com/zh-CN/library/ms132741)
&nbsp; 
在将项添加到该列表之前发生。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[ListChanged](http://msdn2.microsoft.com/zh-CN/library/ms132742)
&nbsp; 
当列表或列表中的项更改时发生。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[ICollection.CopyTo](http://msdn2.microsoft.com/zh-CN/library/bb359761)
&nbsp; 
从特定的 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 索引处开始，将 [ICollection](http://msdn2.microsoft.com/zh-CN/library/b1ht6113) 的元素复制到一个 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 中。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IEnumerable.GetEnumerator](http://msdn2.microsoft.com/zh-CN/library/bb292894)
&nbsp; 
返回一个循环访问集合的枚举数。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Add](http://msdn2.microsoft.com/zh-CN/library/bb344391)
&nbsp; 
将某项添加到 [IList](http://msdn2.microsoft.com/zh-CN/library/30ft6hw7) 中。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Contains](http://msdn2.microsoft.com/zh-CN/library/bb354791)
&nbsp; 
确定 [IList](http://msdn2.microsoft.com/zh-CN/library/30ft6hw7) 是否包含特定值。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.IndexOf](http://msdn2.microsoft.com/zh-CN/library/bb346828)
&nbsp; 
确定 [IList](http://msdn2.microsoft.com/zh-CN/library/30ft6hw7) 中特定项的索引。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Insert](http://msdn2.microsoft.com/zh-CN/library/bb341421)
&nbsp; 
将某项插入 [IList](http://msdn2.microsoft.com/zh-CN/library/30ft6hw7) 中指定的索引处。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IList.Remove](http://msdn2.microsoft.com/zh-CN/library/bb291893)
&nbsp; 
从 [IList](http://msdn2.microsoft.com/zh-CN/library/30ft6hw7) 中移除特定对象的第一个匹配项。
（继承自 [Collection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132397)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IBindingList.AddIndex](http://msdn2.microsoft.com/zh-CN/library/bb302762)
&nbsp; 
For a description of this member, see [AddIndex](http://msdn2.microsoft.com/zh-CN/library/52d9sfa1).
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IBindingList.AddNew](http://msdn2.microsoft.com/zh-CN/library/bb340728)
&nbsp; 
将新项添加到列表。有关更多信息，请参见 [AddNew](http://msdn2.microsoft.com/zh-CN/library/6td34t05)。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IBindingList.ApplySort](http://msdn2.microsoft.com/zh-CN/library/bb358213)
&nbsp; 
根据 [PropertyDescriptor](http://msdn2.microsoft.com/zh-CN/library/3cfx2yfs) 和 [ListSortDirection](http://msdn2.microsoft.com/zh-CN/library/7t4xtd1d) 对列表进行排序。有关此成员的完整说明，请参见 [ApplySort](http://msdn2.microsoft.com/zh-CN/library/6y3c1bfb)。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IBindingList.Find](http://msdn2.microsoft.com/zh-CN/library/bb353581)
&nbsp; 
有关此成员的说明，请参见 [Find](http://msdn2.microsoft.com/zh-CN/library/36ywax4h)。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IBindingList.RemoveIndex](http://msdn2.microsoft.com/zh-CN/library/bb354914)
&nbsp; 
有关此成员的说明，请参见 [RemoveIndex](http://msdn2.microsoft.com/zh-CN/library/8xa2bkt6)。
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
[IBindingList.RemoveSort](http://msdn2.microsoft.com/zh-CN/library/bb350452)
&nbsp; 
有关此成员的说明，请参见 [RemoveSort](http://msdn2.microsoft.com/zh-CN/library/5yft1s87)
（继承自 [BindingList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132679)）

## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
