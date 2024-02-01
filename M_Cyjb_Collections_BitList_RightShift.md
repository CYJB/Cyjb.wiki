# BitList.RightShift 方法 
 

将当前 <a href="T_Cyjb_Collections_BitList">BitList</a> 中的所有位值右移 *offset* 位。 这里的右移是向着索引减小的方向移动。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public BitList RightShift(
	int offset
)
```


#### 参数
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要右移的位数，实际的移位数会对 <a href="P_Cyjb_Collections_BitList_Count">Count</a> 取模。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Collections_BitList">BitList</a><br />当前 <a href="T_Cyjb_Collections_BitList">BitList</a> 对象。

## 参见


#### Reference
<a href="T_Cyjb_Collections_BitList">BitList 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />