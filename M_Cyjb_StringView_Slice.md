# StringView.Slice 方法 
 

返回从指定位置开始指定长度的子字符串视图。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public StringView Slice(
	int startIndex,
	int length
)
```


#### 参数
&nbsp;<dl><dt>startIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />子字符串视图的起始位置。</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />子字符串视图的长度。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />子字符串视图。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*startIndex* 小于零或大于当前字符串视图的长度。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>`startIndex + length` 表示的位置不在当前字符串视图内。</td></tr></table>

## Remarks
该方法是为了支持 <a href="https://learn.microsoft.com/dotnet/api/system.range" target="_blank" rel="noopener noreferrer">Range</a> 操作。

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />