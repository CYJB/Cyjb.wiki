# ReadOnlyPrefixTree(*TValue*) 类
 

表示只读的前缀树。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">Cyjb.Collections.ObjectModel.ReadOnlyDictionaryBase</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, *TValue*)<br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.ReadOnlyPrefixTree(TValue)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public class ReadOnlyPrefixTree<TValue> : ReadOnlyDictionaryBase<string, TValue>

```


#### 类型参数
&nbsp;<dl><dt>TValue</dt><dd>前缀树的值的类型。</dd></dl>&nbsp;
The ReadOnlyPrefixTree(TValue) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1__ctor_1">ReadOnlyPrefixTree(TValue)(IEnumerable(KeyValuePair(String, TValue)))</a></td><td>
使用指定的内容初始化 ReadOnlyPrefixTree(TValue) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1__ctor">ReadOnlyPrefixTree(TValue)(ReadOnlyPrefixTreeData(TValue))</a></td><td>
使用指定的预构建前缀树数据初始化 ReadOnlyPrefixTree(TValue) 类的新实例。</td></tr></table>&nbsp;
<a href="#readonlyprefixtree(*tvalue*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ReadOnlyPrefixTree_1_Count">Count</a></td><td>
获取当前前缀树包含的元素数。
 (重写 <a href="P_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_Count">ReadOnlyDictionaryBase(TKey, TValue).Count</a>.)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_Item">Item</a></td><td>
获取或设置具有指定键的元素。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">ReadOnlyDictionaryBase(TKey, TValue)</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ReadOnlyPrefixTree_1_Keys">Keys</a></td><td>
获取包含当前前缀树的键的 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1" target="_blank" rel="noopener noreferrer">ICollection(T)</a>。
 (重写 <a href="P_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_Keys">ReadOnlyDictionaryBase(TKey, TValue).Keys</a>.)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ReadOnlyPrefixTree_1_Values">Values</a></td><td>
获取包含当前前缀树的值的 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.icollection-1" target="_blank" rel="noopener noreferrer">ICollection(T)</a>。
 (重写 <a href="P_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_Values">ReadOnlyDictionaryBase(TKey, TValue).Values</a>.)</td></tr></table>&nbsp;
<a href="#readonlyprefixtree(*tvalue*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1_ContainsKey">ContainsKey</a></td><td>
确定当前前缀树是否包含带有指定键的元素。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_ContainsKey">ReadOnlyDictionaryBase(TKey, TValue).ContainsKey(TKey)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1_GetData">GetData</a></td><td>
返回当前前缀树的底层数据，用于序列化预构建的前缀树，减少运行时构建耗时。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问前缀树的枚举器。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_GetEnumerator">ReadOnlyDictionaryBase(TKey, TValue).GetEnumerator()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1_GetItem">GetItem</a></td><td>
获取具有指定键的元素。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_GetItem">ReadOnlyDictionaryBase(TKey, TValue).GetItem(TKey)</a>.)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_GetSyncRoot">GetSyncRoot</a></td><td>
获取一个可用于同步对当前字典的访问的对象。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2">ReadOnlyDictionaryBase(TKey, TValue)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1_TryGetValue">TryGetValue</a></td><td>
获取与指定键关联的值。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyDictionaryBase_2_TryGetValue">ReadOnlyDictionaryBase(TKey, TValue).TryGetValue(TKey, TValue)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1_TryMatchLongest">TryMatchLongest</a></td><td>
匹配最长的前缀。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyPrefixTree_1_TryMatchShortest">TryMatchShortest</a></td><td>
匹配最短的前缀。</td></tr></table>&nbsp;
<a href="#readonlyprefixtree(*tvalue*)-类">Back to Top</a>

## Remarks
使用双数组表示，占用内存与字符集大小有关。注意会认为 `null` 和空字符串是相同的。

## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />