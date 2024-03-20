# ListStack(*T*).Item 属性 (Int32)
 

获取或设置堆栈距离栈顶指定偏移处的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public T this[
	int offset
] { get; set; }
```


#### 参数
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要获取的元素距离栈顶从零开始的偏移。</dd></dl>

#### 属性值
Type: <a href="T_Cyjb_Collections_ListStack_1">*T*</a><br />指定偏移处的元素。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist-1.item#system-collections-generic-ireadonlylist-1-item(system-int32)" target="_blank" rel="noopener noreferrer">IReadOnlyList(T).Item(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*offset* 不是 <a href="T_Cyjb_Collections_ListStack_1">ListStack(T)</a> 中的有效偏移。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ListStack_1">ListStack(T) 类</a><br /><a href="Overload_Cyjb_Collections_ListStack_1_Item">Item 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />