# ListQueue(*T*).TryDequeue 方法 
 

尝试删除并返回队列开始处的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool TryDequeue(
	out T? result
)
```


#### 参数
&nbsp;<dl><dt>result</dt><dd>Type: <a href="T_Cyjb_Collections_ListQueue_1">*T*</a><br />队列开始处的元素，如果不存在则为 *T* 的默认值。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果队列不是空的，则为 `true`；否则为 `false`。

## 参见


#### Reference
<a href="T_Cyjb_Collections_ListQueue_1">ListQueue(T) 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />