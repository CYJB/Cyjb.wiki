# LineLocator 类
 

提供可以用于定位行位置的功能，支持 \n（Unix） 和 \r\n（Windows） 作为换行符。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Text.LineLocator<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public sealed class LineLocator
```

The LineLocator type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LineLocator__ctor">LineLocator()</a></td><td>
使用默认的 Tab 宽度(4)初始化 LineLocator 类的新实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LineLocator__ctor_1">LineLocator(Int32)</a></td><td>
使用指定的 Tab 宽度初始化 LineLocator 类的新实例。</td></tr></table>&nbsp;
<a href="#linelocator-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Text_LineLocator_TabSize">TabSize</a></td><td>
获取 Tab 的宽度。</td></tr></table>&nbsp;
<a href="#linelocator-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LineLocator_GetPosition">GetPosition</a></td><td>
返回指定字符索引的行位置。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Text_LineLocator_Read">Read</a></td><td>
读取指定的字符范围。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr></table>&nbsp;
<a href="#linelocator-类">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_Text_LineLocator_TabSizeMark">TabSizeMark</a></td><td>
表示 Tab 的宽度标记。</td></tr></table>&nbsp;
<a href="#linelocator-类">Back to Top</a>

## 扩展方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共扩展器方法](media/pubextension.gif "公共扩展器方法")</td><td><a href="M_Cyjb_Text_LineLocatorUtil_GetSpan">GetSpan</a></td><td>
返回指定文本范围的行位置范围。
 (由 <a href="T_Cyjb_Text_LineLocatorUtil">LineLocatorUtil</a> 定义。)</td></tr></table>&nbsp;
<a href="#linelocator-类">Back to Top</a>

## Remarks
对行位置定位方法的详细解释，请参见我的 C# 词法分析器系列博文 <a href="http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html#SourceLocation" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（二）输入缓冲和代码定位》</a>。

## 参见


#### Reference
<a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />

#### Other Resources
<a href="http://www.cnblogs.com/cyjb/archive/p/LexerInputBuffer.html#SourceLocation" target="_blank" rel="noopener noreferrer">
            《C# 词法分析器（二）输入缓冲和代码定位》</a><br />