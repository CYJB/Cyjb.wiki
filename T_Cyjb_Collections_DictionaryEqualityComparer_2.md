# DictionaryEqualityComparer(*TKey*, *TValue*) 类
 

表示根据内容比较 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary(TKey, TValue)</a> 字典的比较器。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.equalitycomparer-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.EqualityComparer</a>(<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary-2" target="_blank" rel="noopener noreferrer">IReadOnlyDictionary</a>(*TKey*, *TValue*))<br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.DictionaryEqualityComparer(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public sealed class DictionaryEqualityComparer<TKey, TValue> : EqualityComparer<IReadOnlyDictionary<TKey, TValue>>

```


#### 类型参数
&nbsp;<dl><dt>TKey</dt><dd>要比较的字典键的类型。</dd><dt>TValue</dt><dd>要比较的字典值的类型。</dd></dl>&nbsp;
The DictionaryEqualityComparer(TKey, TValue) type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_DictionaryEqualityComparer_2_Equals">Equals(IReadOnlyDictionary(TKey, TValue), IReadOnlyDictionary(TKey, TValue))</a></td><td>
确定指定的对象是否相等。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.equalitycomparer-1.equals#system-collections-generic-equalitycomparer-1-equals(-0-0)" target="_blank" rel="noopener noreferrer">EqualityComparer(T).Equals(T, T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode()</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_DictionaryEqualityComparer_2_GetHashCode">GetHashCode(IReadOnlyDictionary(TKey, TValue))</a></td><td>
返回指定对象的哈希代码，使用 MurmurHash3 的无序版本。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.equalitycomparer-1.gethashcode#system-collections-generic-equalitycomparer-1-gethashcode(-0)" target="_blank" rel="noopener noreferrer">EqualityComparer(T).GetHashCode(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#dictionaryequalitycomparer(*tkey*,-*tvalue*)-类">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_Collections_DictionaryEqualityComparer_2_Default">Default</a></td><td>
获取默认的相等比较器。</td></tr></table>&nbsp;
<a href="#dictionaryequalitycomparer(*tkey*,-*tvalue*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />