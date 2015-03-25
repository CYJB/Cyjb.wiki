# TokenReader&lt;T&gt;.GetEnumerator 方法 #

返回一个循环访问集合的枚举器。

**命名空间：** [Cyjb.Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public IEnumerator<Token<T>> GetEnumerator ()


**返回值**  

&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerator](http://msdn2.microsoft.com/zh-CN/library/78dfe2yb)<[Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenReader`1)>>  
&nbsp;&nbsp;可用于循环访问集合的 [IEnumerator&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/78dfe2yb)。

## 备注 ##

在枚举的时候，[TokenReader&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenReader`1) 会不断的读出词法单元，应当总是只使用一个枚举器。在使用多个枚举器时，他们之间会相互干扰，导致枚举值与期望的不同。如果需要多次枚举，必须将词法单元缓存到数组中，再进行枚举。

## 请参见 ##

**参考**

 - [TokenReader&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenReader`1)
 - [Cyjb.Text 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
