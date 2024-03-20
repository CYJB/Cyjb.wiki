# UInt64Util 类
 

提供对 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 的扩展方法。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.UInt64Util<br />
**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static class UInt64Util
```

The UInt64Util type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_CeilingPowerOf2">CeilingPowerOf2</a></td><td>
返回大于或等于指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 的最小的 `2` 的幂次。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_CountBits">CountBits</a></td><td>
计算指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 的二进制表示中 `1` 的个数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_CountTrailingBits">CountTrailingBits</a></td><td>
计算指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 的二进制表示中末尾连续 `1` 的个数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_CountTrailingZeroBits">CountTrailingZeroBits</a></td><td>
计算指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 的二进制表示中末尾连续 `0` 的个数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_IsPowerOf2">IsPowerOf2</a></td><td>
判断指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 是否是 `2` 的幂。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_LogBase10">LogBase10</a></td><td>
计算指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 以 `10` 为底的对数值，得到的结果是大于等于当前值的最小对数值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_LogBase2">LogBase2</a></td><td>
计算指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 以 `2` 为底的对数值，得到的结果是大于等于当前值的最小对数值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_NextBitPermutation">NextBitPermutation</a></td><td>
返回指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 二进制表示的下一字典序排列。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_Parity">Parity</a></td><td>
计算指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 的偶校验位。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_UInt64Util_ReverseBits">ReverseBits</a></td><td>
将指定 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 的二进制位逆序。</td></tr></table>&nbsp;
<a href="#uint64util-类">Back to Top</a>

## Remarks
位运算的算法来自于 <a href="http://graphics.stanford.edu/~seander/bithacks.html" target="_blank" rel="noopener noreferrer">Bit Twiddling Hacks</a>。

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />

#### Other Resources
<a href="http://graphics.stanford.edu/~seander/bithacks.html" target="_blank" rel="noopener noreferrer">Bit Twiddling Hacks</a><br />