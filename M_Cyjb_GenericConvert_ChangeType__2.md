# GenericConvert.ChangeType(*TInput*, *TOutput*) 方法 (*TInput*)
 

返回指定类型的对象，其值等效于指定对象。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static TOutput ChangeType<TInput, TOutput>(
	TInput value
)

```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: *TInput*<br />要转换的对象。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>TInput</dt><dd>要转换的对象的类型。</dd><dt>TOutput</dt><dd>要将 *value* 转换到的类型。</dd></dl>

#### 返回值
Type: *TOutput*<br />一个对象，其类型为 *TOutput*， 并且其值等效于 *value*。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidcastexception" target="_blank" rel="noopener noreferrer">InvalidCastException</a></td><td>不支持此转换。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_GenericConvert">GenericConvert 类</a><br /><a href="Overload_Cyjb_GenericConvert_ChangeType">ChangeType 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />