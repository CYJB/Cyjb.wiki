# MersenneTwister.NextInt64 方法 (Int64, Int64)
 

返回在指定范围内的随机整数。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public virtual long NextInt64(
	long minValue,
	long maxValue
)
```


#### 参数
&nbsp;<dl><dt>minValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank" rel="noopener noreferrer">System.Int64</a><br />要生成的随机数的下界（随机数可取该下界值）。</dd><dt>maxValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank" rel="noopener noreferrer">System.Int64</a><br />要生成的随机数的上限（随机数不能取该上限值）。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank" rel="noopener noreferrer">Int64</a><br />大于或等于 *minValue* 且小于 *maxValue* 的 64 位有符号整数。

## 参见


#### Reference
<a href="T_Cyjb_MersenneTwister">MersenneTwister 类</a><br /><a href="Overload_Cyjb_MersenneTwister_NextInt64">NextInt64 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />