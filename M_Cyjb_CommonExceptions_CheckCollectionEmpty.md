# CommonExceptions.CheckCollectionEmpty 方法 
 

检查指定的集合，如果长度为零则抛出相应异常。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static void CheckCollectionEmpty(
	ICollection? collection,
	string? paramName = null
)
```


#### 参数
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.icollection" target="_blank" rel="noopener noreferrer">System.Collections.ICollection</a><br />要检查的集合。</dd><dt>paramName (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />集合参数的名称。</dd></dl>

#### 返回值
Type: <br /><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a> 对象。

## 参见


#### Reference
<a href="T_Cyjb_CommonExceptions">CommonExceptions 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />