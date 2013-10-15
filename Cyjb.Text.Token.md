# Token 类 #

表示一个词法单元。在比较时不考虑 [Value](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.Value) 属性。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Text.Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token)

**命名空间：** [Cyjb.Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public class Token : IEquatable<Token>

**Token** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Token(string, string, SourceLocation)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token..ctor_String,String,SourceLocation)
&nbsp; 
使用词法单元的相关信息初始化 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 类的新实例。结束位置会被置为无效位置。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Token(string, string, SourceLocation, SourceLocation)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token..ctor_String,String,SourceLocation,SourceLocation)
&nbsp; 
使用词法单元的相关信息初始化 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Token(string, string, SourceLocation, SourceLocation, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token..ctor_String,String,SourceLocation,SourceLocation,Object)
&nbsp; 
使用词法单元的相关信息初始化 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[End](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.End)
&nbsp; 
获取词法单元的结束位置。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Id](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.Id)
&nbsp; 
获取词法单元的标识符。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsEndOfFile](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.IsEndOfFile)
&nbsp; 
获取当前词法单元是否表示文件的结束。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Start](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.Start)
&nbsp; 
获取词法单元的起始位置。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Text](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.Text)
&nbsp; 
获取词法单元的文本。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Value](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.Value)
&nbsp; 
获取词法单元的值。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.Equals_Object)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token)。
（重写 [Object.Equals(object)](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(Token)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.Equals_Token)
&nbsp; 
指示当前对象是否等于同一类型的另一个对象。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/4k87zsw7)
&nbsp; 
允许 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 在“垃圾回收”回收 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 之前尝试释放资源并执行其他清理操作。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetEndOfFile(SourceLocation)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.GetEndOfFile_SourceLocation)
&nbsp; 
返回表示文件结束的词法单元。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetEndOfFile(SourceLocation, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.GetEndOfFile_SourceLocation,Object)
&nbsp; 
返回表示文件结束的词法单元。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.GetHashCode)
&nbsp; 
用于 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 类型的哈希函数。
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
[ToString](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.ToString)
&nbsp; 
返回当前对象的字符串表示形式。
（重写 [Object.ToString()](http://msdn2.microsoft.com/zh-CN/library/7bxwbwt2)）

## 运算符 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Equality](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.op_Equality)
&nbsp; 
判断两个 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 是否相同。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Inequality](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.op_Inequality)
&nbsp; 
判断两个 [Token](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token) 是否不同。


## 字段 ##

![公共字段](http://i.msdn.microsoft.com/dynimg/IC157541.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EndOfFile](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text.Token.EndOfFile)
&nbsp; 
表示文件结束的词法单元标识符。


## 请参见 ##

**参考**

 - [Cyjb.Text 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Text)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
