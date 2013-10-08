# BitListEqualityComparer 类 #

表示根据内容比较 
[BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 集合的比较器。

## 继承层次结构 ##

 - **System.Object**
 - &nbsp;&nbsp;**System.Collections.Generic.EqualityComparer&lt;T&gt;**
 - &nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Collections.BitListEqualityComparer](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer)

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class BitListEqualityComparer : EqualityComparer<BitList>, 
		IEqualityComparer, IEqualityComparer<BitList>

**BitListEqualityComparer** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitListEqualityComparer()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer..ctor)
&nbsp; 
初始化 
[BitListEqualityComparer](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Default](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer.Default)
&nbsp; 
返回一个默认的相等比较器。。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[BitListEqualityComparer()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer..ctor)
&nbsp; 
初始化 
[BitListEqualityComparer](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer) 类的新实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**Equals(object)**
&nbsp; 
确定指定的 
**Object** 是否等于当前的 
**Object**。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals(BitList, BitList)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer.Equals_BitList,BitList)
&nbsp; 
确定指定的对象是否相等。


![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**Finalize**
&nbsp; 
允许 
**Object** 在“垃圾回收”回收 
**Object** 之前尝试释放资源并执行其他清理操作。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetHashCode**
&nbsp; 
用作特定类型的哈希函数。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode(BitList)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer.GetHashCode_BitList)
&nbsp; 
返回指定对象的哈希代码。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**GetType**
&nbsp; 
获取当前实例的 
**Type**。
（继承自 **Object**）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
**MemberwiseClone**
&nbsp; 
创建当前 
**Object** 的浅表副本。
（继承自 **Object**）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
**ToString**
&nbsp; 
返回表示当前 
**Object** 的 
**String**。
（继承自 **Object**）

## 显式接口实现 ##

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IEqualityComparer.Equals**
&nbsp; 
确定指定的对象是否相等。
（继承自 **EqualityComparer&lt;T&gt;**）

![显式接口实现](http://i.msdn.microsoft.com/dynimg/IC141795.gif)
![私有方法](http://i.msdn.microsoft.com/dynimg/IC6709.gif)
&nbsp; 
**IEqualityComparer.GetHashCode**
&nbsp; 
返回指定对象的哈希代码。
（继承自 **EqualityComparer&lt;T&gt;**）

## 请参见 ##

 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
