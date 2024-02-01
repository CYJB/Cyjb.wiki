# DictionaryBase(*TKey*, *TValue*) 类
 

为泛型字典提供基类。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Collections.ObjectModel.DictionaryBase(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
[SerializableAttribute]
public abstract class DictionaryBase<TKey, TValue> : IDictionary<TKey, TValue>, 
	ICollection<KeyValuePair<TKey, TValue>>, IEnumerable<KeyValuePair<TKey, TValue>>, 
	IEnumerable, IReadOnlyDictionary<TKey, TValue>, IReadOnlyCollection<KeyValuePair<TKey, TValue>>, 
	IDictionary, ICollection

```


#### 类型参数
&nbsp;<dl><dt>TKey</dt><dd>字典中的键的类型。</dd><dt>TValue</dt><dd>字典中的值的类型。</dd></dl>&nbsp;
The DictionaryBase(TKey, TValue) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2__ctor">DictionaryBase(TKey, TValue)</a></td><td>
初始化 DictionaryBase(TKey, TValue) 类的新实例。</td></tr></table>&nbsp;
<a href="#dictionarybase(*tkey*,-*tvalue*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_DictionaryBase_2_Count">Count</a></td><td>
获取当前字典包含的元素数。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_DictionaryBase_2_Item">Item</a></td><td>
获取或设置具有指定键的元素。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_DictionaryBase_2_Keys">Keys</a></td><td>
获取包含当前字典的键的 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1" target="_blank" rel="noopener noreferrer">ICollection(T)</a>。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_DictionaryBase_2_Values">Values</a></td><td>
获取包含当前字典的值的 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1" target="_blank" rel="noopener noreferrer">ICollection(T)</a>。</td></tr></table>&nbsp;
<a href="#dictionarybase(*tkey*,-*tvalue*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_Add">Add</a></td><td>
向当前字典添加一个带有所提供的键和值的元素。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_CheckIsReadOnly">CheckIsReadOnly</a></td><td>
检查当前字典是否是只读的。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_Clear">Clear</a></td><td>
从当前字典中移除所有元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_ContainsKey">ContainsKey</a></td><td>
确定当前字典是否包含带有指定键的元素。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问字典的枚举器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_GetSyncRoot">GetSyncRoot</a></td><td>
获取一个可用于同步对当前字典的访问的对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_Remove">Remove</a></td><td>
从当字典中移除包含指定键的元素。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_SetCollectionReadOnly">SetCollectionReadOnly</a></td><td>
将当前字典设置为只读的。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_DictionaryBase_2_TryGetValue">TryGetValue</a></td><td>
获取与指定键关联的值。</td></tr></table>&nbsp;
<a href="#dictionarybase(*tkey*,-*tvalue*)-类">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AddRange__1">AddRange(KeyValuePair(TKey, TValue))</a></td><td>
将指定集合的元素添加到当前集合中。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AsReadOnly__1">AsReadOnly(KeyValuePair(TKey, TValue))</a></td><td>
返回当前集合的只读包装。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_EnumerableUtil_IsDistinct__1">IsDistinct(KeyValuePair(TKey, TValue))</a></td><td>
判断序列中是否不包含重复元素。
 (由 <a href="T_Cyjb_Collections_EnumerableUtil">EnumerableUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#dictionarybase(*tkey*,-*tvalue*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />