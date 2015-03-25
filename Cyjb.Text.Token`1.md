# Token&lt;T&gt; 类 #

表示一个词法单元。在比较时不考虑 [Value](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.Value) 属性。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Text.Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1)>

**命名空间：** [Cyjb.Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public class Token<T> : ISourceLocatable, IEquatable<Token<T>>

**类型参数**

T : 词法单元标识符的类型，必须是一个枚举类型。

**Token&lt;T&gt;** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Token&lt;T&gt;(T, string, ISourceLocatable)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1..ctor_T,String,ISourceLocatable)
&nbsp; 
使用词法单元的相关信息初始化 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Token&lt;T&gt;(T, string, ISourceLocatable, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1..ctor_T,String,ISourceLocatable,Object)
&nbsp; 
使用词法单元的相关信息初始化 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Token&lt;T&gt;(T, string, SourcePosition)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1..ctor_T,String,SourcePosition)
&nbsp; 
使用词法单元的相关信息初始化 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类的新实例。起始位置和结束位置都会被设置为 *loc*。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Token&lt;T&gt;(T, string, SourcePosition, SourcePosition)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1..ctor_T,String,SourcePosition,SourcePosition)
&nbsp; 
使用词法单元的相关信息初始化 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Token&lt;T&gt;(T, string, SourcePosition, SourcePosition, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1..ctor_T,String,SourcePosition,SourcePosition,Object)
&nbsp; 
使用词法单元的相关信息初始化 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[End](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.End)
&nbsp; 
获取词法单元的结束位置。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Id](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.Id)
&nbsp; 
获取词法单元的标识符。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsEndOfFile](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.IsEndOfFile)
&nbsp; 
获取当前词法单元是否表示文件的结束。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.Start)
&nbsp; 
获取词法单元的起始位置。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.Text)
&nbsp; 
获取词法单元的文本。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Value](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.Value)
&nbsp; 
获取词法单元的值。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(Token&lt;T&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.Equals_Token{T})
&nbsp; 
指示当前对象是否等于同一类型的另一个对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1)。
（重写 [Object.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许对象在“垃圾回收”回收之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetEndOfFile(SourcePosition)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.GetEndOfFile_SourcePosition)
&nbsp; 
返回表示文件结束的词法单元。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetEndOfFile(SourcePosition, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.GetEndOfFile_SourcePosition,Object)
&nbsp; 
返回表示文件结束的词法单元。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.GetHashCode)
&nbsp; 
用于 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 类型的哈希函数。
（重写 [Object.GetHashCode()](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)）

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
[ToString](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.ToString)
&nbsp; 
返回当前对象的字符串表示形式。
（重写 [Object.ToString()](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.op_Equality)
&nbsp; 
判断两个 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.op_Inequality)
&nbsp; 
判断两个 [Token&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1) 是否不同。


## 字段 ##

![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EndOfFile](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.EndOfFile)
&nbsp; 
表示文件结束的词法单元标识符。


![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Error](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token`1.Error)
&nbsp; 
表示语法产生式的错误的特殊标识符。


## 备注 ##

*T* 必须的枚举类型，使用该类型的特殊值 ``-1`` 用于表示文件结束，``-2`` 表示语法产生式的错误。

## 请参见 ##

**参考**

 - [Cyjb.Text 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
