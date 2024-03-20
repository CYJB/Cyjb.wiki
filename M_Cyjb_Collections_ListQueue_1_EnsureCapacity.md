# ListQueue(*T*).EnsureCapacity 方法 
 

确保队列至少具有指定容量。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public int EnsureCapacity(
	int capacity
)
```


#### 参数
&nbsp;<dl><dt>capacity</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要确保的最小容量。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />当前队列的新容量。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*capacity* 小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ListQueue_1">ListQueue(T) 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />