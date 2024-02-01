# BitList.Resize 方法 
 

将当前列表调整为指定的新大小。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public BitList Resize(
	int newCount,
	bool defaultValue = false
)
```


#### 参数
&nbsp;<dl><dt>newCount</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要调整到的大小。</dd><dt>defaultValue (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />扩展列表大小时的默认值。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Collections_BitList">BitList</a><br />调整后的当前列表。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*newCount* 小于零。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_BitList">BitList 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />