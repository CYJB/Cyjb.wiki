# IRangeCollection(*T*) 接口
 

表示可以使用范围表示的集合。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public interface IRangeCollection<T> : IEnumerable<T>, 
	IEnumerable
where T : Object, IComparable<T>

```


#### 类型参数
&nbsp;<dl><dt>T</dt><dd>集合中元素的类型。</dd></dl>&nbsp;
The IRangeCollection(T) type exposes the following members.


## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_IRangeCollection_1_Count">Count</a></td><td>
获取当前集合包含的元素数。</td></tr></table>&nbsp;
<a href="#irangecollection(*t*)-接口">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1.getenumerator#system-collections-generic-ienumerable-1-getenumerator" target="_blank" rel="noopener noreferrer">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">IEnumerable</a>(*T*)。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_IRangeCollection_1_Ranges">Ranges</a></td><td>
返回一个循环访问元素范围的枚举器。</td></tr></table>&nbsp;
<a href="#irangecollection(*t*)-接口">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_EnumerableUtil_IsDistinct__1">IsDistinct(T)</a></td><td>
判断序列中是否不包含重复元素。
 (由 <a href="T_Cyjb_Collections_EnumerableUtil">EnumerableUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#irangecollection(*t*)-接口">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />