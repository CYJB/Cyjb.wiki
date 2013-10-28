# TokenParser&lt;T&gt; 类 #

表示词法单元的分析器。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Text.TokenParser](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenParser`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenParser`1)>

**命名空间：** [Cyjb.Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public abstract class TokenParser<T>

**类型参数**

T : 词法单元标识符的类型，必须是一个枚举类型。

**TokenParser&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[TokenParser&lt;T&gt;()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenParser`1..ctor)
&nbsp; 
初始化 [TokenParser&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenParser`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Result](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenParser`1.Result)
&nbsp; 
获取词法单元的分析结果。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Parse(IEnumerable&lt;Token&lt;T&gt;&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenParser`1.Parse_IEnumerable{Token{T}})
&nbsp; 
分析指定的词法单元序列。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Parse(Token&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.TokenParser`1.Parse_Token{T})
&nbsp; 
分析当前的词法单元。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)
&nbsp; 
返回表示当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

## 请参见 ##

**参考**

 - [Cyjb.Text 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
