# TextReaderUtil.Combine 方法 (IEnumerable(Variant(TextReader, String)))
 

组合指定的多个文本读取器，返回按顺序依次读取的新文本读取器。

**Namespace:**&nbsp;<a href="N_Cyjb_IO">Cyjb.IO</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static TextReader Combine(
	IEnumerable<Variant<TextReader, string>> sources
)
```


#### 参数
&nbsp;<dl><dt>sources</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="T_Cyjb_Variant_2">Variant</a>(<a href="https://docs.microsoft.com/dotnet/api/system.io.textreader" target="_blank" rel="noopener noreferrer">TextReader</a>, <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>))<br />要组合的源文本读取器或字符串。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.textreader" target="_blank" rel="noopener noreferrer">TextReader</a><br />组合后的文本读取器。

## 参见


#### Reference
<a href="T_Cyjb_IO_TextReaderUtil">TextReaderUtil 类</a><br /><a href="Overload_Cyjb_IO_TextReaderUtil_Combine">Combine 重载</a><br /><a href="N_Cyjb_IO">Cyjb.IO 命名空间</a><br />