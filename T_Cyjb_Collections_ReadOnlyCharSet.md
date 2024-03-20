# ReadOnlyCharSet 类
 

表示字符的只读有序集合。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1">Cyjb.Collections.ObjectModel.ReadOnlyCollectionBase</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1">Cyjb.Collections.ObjectModel.ReadOnlySetBase</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.ReadOnlyCharSet<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class ReadOnlyCharSet : ReadOnlySetBase<char>, 
	ICollection<char>, IEnumerable<char>, IEnumerable, IEquatable<ReadOnlyCharSet>, 
	IRangeCollection<char>
```

The ReadOnlyCharSet type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet__ctor">ReadOnlyCharSet()</a></td><td>
初始化 ReadOnlyCharSet 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet__ctor_1">ReadOnlyCharSet(IEnumerable(Char))</a></td><td>
使用指定的元素初始化 ReadOnlyCharSet 类的新实例。</td></tr></table>&nbsp;
<a href="#readonlycharset-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_ReadOnlyCharSet_Count">Count</a></td><td>
获取当前集合包含的字符数。
 (重写 <a href="P_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_Count">ReadOnlyCollectionBase(T).Count</a>.)</td></tr></table>&nbsp;
<a href="#readonlycharset-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_Contains">Contains</a></td><td>
确定当前集合是否包含指定字符。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_Contains">ReadOnlyCollectionBase(T).Contains(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_CopyTo">CopyTo</a></td><td>
从特定的 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 索引处开始，将当前集合 的元素复制到一个 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 中。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1">ReadOnlyCollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_Equals_1">Equals(Object)</a></td><td>
确定指定对象是否等于当前对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Object.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_Equals">Equals(ReadOnlyCharSet)</a></td><td>
指示当前对象是否等于同一类型的另一个对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_FromRange">FromRange</a></td><td>
从指定的范围字符串初始化 ReadOnlyCharSet 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问集合的枚举器。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlyCollectionBase_1_GetEnumerator">ReadOnlyCollectionBase(T).GetEnumerator()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希代码。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">Object.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_IsProperSubsetOf">IsProperSubsetOf</a></td><td>
确定当前集合是否为指定集合的真子集合。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1_IsProperSubsetOf">ReadOnlySetBase(T).IsProperSubsetOf(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_IsProperSupersetOf">IsProperSupersetOf</a></td><td>
确定当前集合是否为指定集合的真超集合。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1_IsProperSupersetOf">ReadOnlySetBase(T).IsProperSupersetOf(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_IsSubsetOf">IsSubsetOf</a></td><td>
确定当前集合是否为指定集合的子集合。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1_IsSubsetOf">ReadOnlySetBase(T).IsSubsetOf(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_IsSupersetOf">IsSupersetOf</a></td><td>
确定当前集合是否为指定集合的超集合。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1_IsSupersetOf">ReadOnlySetBase(T).IsSupersetOf(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_Overlaps">Overlaps</a></td><td>
确定当前集合是否与指定的集合重叠。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1_Overlaps">ReadOnlySetBase(T).Overlaps(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_RangeCount">RangeCount</a></td><td>
返回当前字符集合包含的范围个数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_Ranges">Ranges</a></td><td>
返回一个循环访问字符范围的枚举器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_SetEquals">SetEquals</a></td><td>
确定当前集合与指定的集合中是否包含相同的元素。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_ReadOnlySetBase_1_SetEquals">ReadOnlySetBase(T).SetEquals(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_ToString">ToString</a></td><td>
返回当前集合的字符串表示。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#readonlycharset-类">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_op_Addition">Addition</a></td><td>
返回两个字符集合的和集(union)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_op_BitwiseAnd">BitwiseAnd</a></td><td>
返回两个字符集合的与集(intersect)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_op_BitwiseOr">BitwiseOr</a></td><td>
返回两个字符集合的或集(union)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_op_ExclusiveOr">ExclusiveOr</a></td><td>
返回两个字符集合的异或集(symmetric except)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_op_LogicalNot">LogicalNot</a></td><td>
返回当前字符集合的非集(negated)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_op_OnesComplement">OnesComplement</a></td><td>
返回当前字符集合的补集(negated)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_ReadOnlyCharSet_op_Subtraction">Subtraction</a></td><td>
返回两个字符集合的差集(except)。</td></tr></table>&nbsp;
<a href="#readonlycharset-类">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AddRange__1">AddRange(Char)</a></td><td>
将指定集合的元素添加到当前集合中。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AsReadOnly__1">AsReadOnly(Char)</a></td><td>
返回当前集合的只读包装。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_EnumerableUtil_IsDistinct__1">IsDistinct(Char)</a></td><td>
判断序列中是否不包含重复元素。
 (由 <a href="T_Cyjb_Collections_EnumerableUtil">EnumerableUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#readonlycharset-类">Back to Top</a>

## Remarks
ReadOnlyCharSet 类采用类似位示图的树状位压缩数组存储字符， 关于该数据结构的更多解释，请参见我的博文 <a href="http://www.cnblogs.com/cyjb/archive/p/BitCharSet.html" target="_blank" rel="noopener noreferrer">
            《基于树状位压缩数组的字符集合》</a>。

## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/BitCharSet.html" target="_blank" rel="noopener noreferrer">
            《基于树状位压缩数组的字符集合》</a><br />