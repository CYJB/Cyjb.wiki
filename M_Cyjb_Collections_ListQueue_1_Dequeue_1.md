# ListQueue(*T*).Dequeue 方法 (Int32)
 

删除队列开始处指定个数的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public void Dequeue(
	int size
)
```


#### 参数
&nbsp;<dl><dt>size</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要删除的元素个数。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidoperationexception" target="_blank" rel="noopener noreferrer">InvalidOperationException</a></td><td>*size* 不是堆栈的有效个数。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ListQueue_1">ListQueue(T) 类</a><br /><a href="Overload_Cyjb_Collections_ListQueue_1_Dequeue">Dequeue 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />