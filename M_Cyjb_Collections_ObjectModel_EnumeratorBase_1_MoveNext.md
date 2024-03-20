# EnumeratorBase(*T*).MoveNext 方法 
 

将枚举数推进到集合的下一个元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool MoveNext()
```


#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果枚举数已成功地推进到下一个元素，则为 `true`； 如果枚举数传递到集合的末尾，则为 `false`。

#### 实现
<a href="https://learn.microsoft.com/dotnet/api/system.collections.ienumerator.movenext#system-collections-ienumerator-movenext" target="_blank" rel="noopener noreferrer">IEnumerator.MoveNext()</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidoperationexception" target="_blank" rel="noopener noreferrer">InvalidOperationException</a></td><td>枚举过程中对集合进行了更改。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_EnumeratorBase_1">EnumeratorBase(T) 类</a><br /><a href="Overload_Cyjb_Collections_ObjectModel_EnumeratorBase_1_MoveNext">MoveNext 重载</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />