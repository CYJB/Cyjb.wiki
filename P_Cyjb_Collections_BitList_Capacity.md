# BitList.Capacity 属性 
 

获取或设置 <a href="T_Cyjb_Collections_BitList">BitList</a> 在不调整大小的情况下能够容纳的元素总数。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public int Capacity { get; set; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />在需要调整大小之前 <a href="T_Cyjb_Collections_BitList">BitList</a> 能够容纳的元素的数目。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>`Capacity` 设置为小于 <a href="P_Cyjb_Collections_BitList_Count">Count</a> 的值。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_BitList">BitList 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />