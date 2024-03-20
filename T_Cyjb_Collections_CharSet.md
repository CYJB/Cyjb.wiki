# CharSet 类
 

表示字符的有序集合。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">Cyjb.Collections.ObjectModel.CollectionBase</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Collections_ObjectModel_SetBase_1">Cyjb.Collections.ObjectModel.SetBase</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Collections.CharSet<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class CharSet : SetBase<char>, 
	ICollection<char>, IEnumerable<char>, IEnumerable, IEquatable<CharSet>, 
	IRangeCollection<char>
```

The CharSet type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet__ctor">CharSet()</a></td><td>
初始化 CharSet 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet__ctor_1">CharSet(IEnumerable(Char))</a></td><td>
使用指定的元素初始化 CharSet 类的新实例。</td></tr></table>&nbsp;
<a href="#charset-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Collections_CharSet_Count">Count</a></td><td>
获取当前集合包含的字符数。
 (重写 <a href="P_Cyjb_Collections_ObjectModel_CollectionBase_1_Count">CollectionBase(T).Count</a>.)</td></tr></table>&nbsp;
<a href="#charset-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Add">Add(Char)</a></td><td>
向当前集内添加字符，并返回一个指示是否已成功添加字符的值。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_Add">SetBase(T).Add(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Add_1">Add(Char, Char)</a></td><td>
将指定字符范围添加到当前集合中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_AddIgnoreCase_1">AddIgnoreCase(Char, CultureInfo)</a></td><td>
向当前集内添加字符及其相应的大/小写字母，并返回一个指示是否已成功添加字符的值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_AddIgnoreCase">AddIgnoreCase(Char, Char, CultureInfo)</a></td><td>
将指定字符范围及其相应的大/小写字母添加到当前集合中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_AddLowercase">AddLowercase</a></td><td>
将当前集合内大写字母对应的小写字母添加到集合中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_AddUppercase">AddUppercase</a></td><td>
将当前集合内小写字母对应的大写字母添加到集合中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_AsReadOnly">AsReadOnly</a></td><td>
返回当前集合的只读包装器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Clear">Clear</a></td><td>
从当前集合中移除所有字符。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Clear">CollectionBase(T).Clear()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Contains">Contains</a></td><td>
确定当前集合是否包含指定字符。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Contains">CollectionBase(T).Contains(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_CopyTo">CopyTo</a></td><td>
从特定的 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 索引处开始，将当前集合 的元素复制到一个 <a href="https://docs.microsoft.com/dotnet/api/system.array" target="_blank" rel="noopener noreferrer">Array</a> 中。
 (继承自 <a href="T_Cyjb_Collections_ObjectModel_CollectionBase_1">CollectionBase(T)</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Equals">Equals(CharSet)</a></td><td>
指示当前对象是否等于同一类型的另一个对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Equals_1">Equals(Object)</a></td><td>
确定指定对象是否等于当前对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Object.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_ExceptWith">ExceptWith</a></td><td>
从当前集合内移除指定集合中的所有元素。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_ExceptWith">SetBase(T).ExceptWith(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_CharSet_FromRange">FromRange</a></td><td>
从指定的范围字符串初始化 CharSet 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_GetEnumerator">GetEnumerator</a></td><td>
返回一个循环访问集合的枚举器。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_GetEnumerator">CollectionBase(T).GetEnumerator()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希代码。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">Object.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_IntersectWith">IntersectWith</a></td><td>
修改当前集合，使当前集合仅包含指定集合中也存在的元素。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IntersectWith">SetBase(T).IntersectWith(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_IsProperSubsetOf">IsProperSubsetOf</a></td><td>
确定当前集合是否为指定集合的真子集合。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IsProperSubsetOf">SetBase(T).IsProperSubsetOf(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_IsProperSupersetOf">IsProperSupersetOf</a></td><td>
确定当前集合是否为指定集合的真超集合。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IsProperSupersetOf">SetBase(T).IsProperSupersetOf(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_IsSubsetOf">IsSubsetOf</a></td><td>
确定当前集合是否为指定集合的子集合。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IsSubsetOf">SetBase(T).IsSubsetOf(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_IsSupersetOf">IsSupersetOf</a></td><td>
确定当前集合是否为指定集合的超集合。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_IsSupersetOf">SetBase(T).IsSupersetOf(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Negated">Negated</a></td><td>
反转当前集合，使集合内容变为之前未包含的字符。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Overlaps">Overlaps</a></td><td>
确定当前集合是否与指定的集合重叠。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_Overlaps">SetBase(T).Overlaps(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_RangeCount">RangeCount</a></td><td>
返回当前字符集合包含的范围个数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Ranges">Ranges</a></td><td>
返回一个循环访问字符范围的枚举器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Remove">Remove(Char)</a></td><td>
从当前集合中移除指定字符。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_CollectionBase_1_Remove">CollectionBase(T).Remove(T)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_Remove_1">Remove(Char, Char)</a></td><td>
从当前集合中移除指定字符范围。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_SetEquals">SetEquals</a></td><td>
确定当前集合与指定的集合中是否包含相同的元素。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_SetEquals">SetBase(T).SetEquals(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_SymmetricExceptWith">SymmetricExceptWith</a></td><td>
修改当前集合，使该集合仅包含当前集合或指定集合中存在的元素（但不可包含两者共有的元素）。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_SymmetricExceptWith">SetBase(T).SymmetricExceptWith(IEnumerable(T))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_ToString">ToString</a></td><td>
返回当前集合的字符串表示。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">Object.ToString()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Collections_CharSet_UnionWith">UnionWith</a></td><td>
修改当前集合，使该集合包含当前集合和指定集合中同时存在的所有元素。
 (重写 <a href="M_Cyjb_Collections_ObjectModel_SetBase_1_UnionWith">SetBase(T).UnionWith(IEnumerable(T))</a>.)</td></tr></table>&nbsp;
<a href="#charset-类">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_CharSet_op_Addition">Addition</a></td><td>
返回两个字符集合的和集(union)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_CharSet_op_BitwiseAnd">BitwiseAnd</a></td><td>
返回两个字符集合的与集(intersect)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_CharSet_op_BitwiseOr">BitwiseOr</a></td><td>
返回两个字符集合的或集(union)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_CharSet_op_ExclusiveOr">ExclusiveOr</a></td><td>
返回两个字符集合的异或集(symmetric except)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_CharSet_op_LogicalNot">LogicalNot</a></td><td>
返回当前字符集合的非集(negated)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_CharSet_op_OnesComplement">OnesComplement</a></td><td>
返回当前字符集合的补集(negated)。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Collections_CharSet_op_Subtraction">Subtraction</a></td><td>
返回两个字符集合的差集(except)。</td></tr></table>&nbsp;
<a href="#charset-类">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AddRange__1">AddRange(Char)</a></td><td>
将指定集合的元素添加到当前集合中。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_CollectionUtil_AsReadOnly__1">AsReadOnly(Char)</a></td><td>
返回当前集合的只读包装。
 (由 <a href="T_Cyjb_Collections_CollectionUtil">CollectionUtil</a> 定义。)</td></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Collections_EnumerableUtil_IsDistinct__1">IsDistinct(Char)</a></td><td>
判断序列中是否不包含重复元素。
 (由 <a href="T_Cyjb_Collections_EnumerableUtil">EnumerableUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#charset-类">Back to Top</a>

## Remarks
CharSet 类采用类似位示图的树状位压缩数组存储字符， 关于该数据结构的更多解释，请参见我的博文 <a href="http://www.cnblogs.com/cyjb/archive/p/BitCharSet.html" target="_blank" rel="noopener noreferrer">
            《基于树状位压缩数组的字符集合》</a>。

## 参见


#### Reference
<a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/BitCharSet.html" target="_blank" rel="noopener noreferrer">
            《基于树状位压缩数组的字符集合》</a><br />