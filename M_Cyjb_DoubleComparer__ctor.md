# DoubleComparer 构造函数 
 

使用比较时要使用的精度，初始化 <a href="T_Cyjb_DoubleComparer">DoubleComparer</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public DoubleComparer(
	double epsilon
)
```


#### 参数
&nbsp;<dl><dt>epsilon</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.double" target="_blank" rel="noopener noreferrer">System.Double</a><br />比较时使用的精度，是比较值的相对差异。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*epsilon* 小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_DoubleComparer">DoubleComparer 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />