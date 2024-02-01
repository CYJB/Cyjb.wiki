# MersenneTwister.NextBytes 方法 (Byte[])
 

用随机数填充指定字节数组的元素。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public override void NextBytes(
	byte[] buffer
)
```


#### 参数
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank" rel="noopener noreferrer">System.Byte</a>[]<br />要用随机数填充的数组。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*buffer* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_MersenneTwister">MersenneTwister 类</a><br /><a href="Overload_Cyjb_MersenneTwister_NextBytes">NextBytes 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />