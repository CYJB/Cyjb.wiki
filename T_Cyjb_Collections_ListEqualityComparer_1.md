# ListEqualityComparer(*T*) 类
 

表示根据内容比较 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList(T)</a> 集合的比较器。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.equalitycomparer-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.EqualityComparer</a>(<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1" target="_blank" rel="noopener noreferrer">IList</a>(*T*))<br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.ListEqualityComparer(T)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public sealed class ListEqualityComparer<T> : EqualityComparer<IList<T>>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>要比较的列表元素的类型。</dd></dl>&nbsp;
The ListEqualityComparer(T) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ListEqualityComparer_1__ctor">ListEqualityComparer(T)()</a></td><td>
初始化 ListEqualityComparer(T) 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ListEqualityComparer_1__ctor_1">ListEqualityComparer(T)(IEqualityComparer(T))</a></td><td>
使用指定的元素比较器初始化 ListEqualityComparer(T) 类的新实例。</td></tr></table>&nbsp;
<a href="#listequalitycomparer(*t*)-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")![静态成员](media/static.gif "静态成员")</td><td><a href="P_Cyjb_Collections_ListEqualityComparer_1_Default">Default</a></td><td>
获取默认的相等比较器。</td></tr></table>&nbsp;
<a href="#listequalitycomparer(*t*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ListEqualityComparer_1_Equals">Equals(IList(T), IList(T))</a></td><td>
确定指定的对象是否相等。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.equalitycomparer-1.equals#system-collections-generic-equalitycomparer-1-equals(-0-0)" target="_blank" rel="noopener noreferrer">EqualityComparer(T).Equals(T, T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode()</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ListEqualityComparer_1_GetHashCode">GetHashCode(IList(T))</a></td><td>
返回指定对象的哈希代码。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.equalitycomparer-1.gethashcode#system-collections-generic-equalitycomparer-1-gethashcode(-0)" target="_blank" rel="noopener noreferrer">EqualityComparer(T).GetHashCode(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#listequalitycomparer(*t*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />