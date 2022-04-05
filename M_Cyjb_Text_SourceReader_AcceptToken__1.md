# SourceReader.AcceptToken(*T*) 方法 
 

将当前位置之前的数据全部丢弃，并以 <a href="T_Cyjb_Text_Token_1">Token(T)</a> 的形式返回被丢弃的数据。 之后的 <a href="M_Cyjb_Text_SourceReader_Unget">Unget()</a> 操作至多回退到当前位置。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public Token<T> AcceptToken<T>(
	T kind,
	Object? value = null
)
where T : struct, new()

```


#### 参数
&nbsp;<dl><dt>kind</dt><dd>Type: *T*<br />返回的 <a href="T_Cyjb_Text_Token_1">Token(T)</a> 的标识符。</dd><dt>value (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br /><a href="T_Cyjb_Text_Token_1">Token(T)</a> 的值。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>词法单元标识符的类型，必须是一个枚举类型。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Text_Token_1">Token</a>(*T*)<br />当前位置之前的数据。

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />