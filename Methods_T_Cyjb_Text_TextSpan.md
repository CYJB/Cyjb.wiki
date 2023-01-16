# TextSpan 方法
 

The <a href="T_Cyjb_Text_TextSpan">TextSpan</a> type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_TextSpan_Combine_1">Combine(TextSpan[])</a></td><td>
返回恰好可以包含指定多个文本范围的最小范围。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Text_TextSpan_Combine">Combine(TextSpan, TextSpan)</a></td><td>
返回恰好可以包含指定两个文本范围的最小范围。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_CompareTo">CompareTo</a></td><td>
将当前对象与同一类型的另一个对象进行比较。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_Contains_1">Contains(Int32)</a></td><td>
返回指定的位置是否包含在当前范围中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_Contains">Contains(TextSpan)</a></td><td>
返回指定的 <a href="T_Cyjb_Text_TextSpan">TextSpan</a> 是否完全包含在当前范围中。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_Deconstruct">Deconstruct</a></td><td>
解构当前文本范围。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_Equals_1">Equals(Object)</a></td><td>
返回当前对象是否等于另一对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_Equals">Equals(TextSpan)</a></td><td>
返回当前对象是否等于同一类型的另一对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希值。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_Intersection">Intersection</a></td><td>
返回当前范围与指定 <a href="T_Cyjb_Text_TextSpan">TextSpan</a> 的相交范围，如果不存在则为 `null`。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_IntersectsWith_1">IntersectsWith(Int32)</a></td><td>
返回指定的位置是否与当前范围相交。相交指的位置在当前范围内或者位于结束位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_IntersectsWith">IntersectsWith(TextSpan)</a></td><td>
返回指定的 <a href="T_Cyjb_Text_TextSpan">TextSpan</a> 是否与当前范围相交。相交指的是两个范围存在重叠， 或者某个范围的结束位置与另一范围的起始位置相同。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_Overlap">Overlap</a></td><td>
返回当前范围与指定 <a href="T_Cyjb_Text_TextSpan">TextSpan</a> 的重叠范围，如果不存在则为 `null`。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_OverlapsWith">OverlapsWith</a></td><td>
返回指定的 <a href="T_Cyjb_Text_TextSpan">TextSpan</a> 是否与当前范围存在重叠。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ValueType.ToString()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_TextSpan_Union">Union</a></td><td>
返回当前范围与指定 <a href="T_Cyjb_Text_TextSpan">TextSpan</a> 的合并范围，如果无法合并则为 `null`。</td></tr></table>&nbsp;
<a href="#textspan-方法">Back to Top</a>

## 参见


#### Reference
<a href="T_Cyjb_Text_TextSpan">TextSpan 结构</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />