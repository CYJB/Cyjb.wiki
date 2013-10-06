# Random&lt;T&gt;(T[,,]) 方法 #

将数组进行随机排序。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static T[,,] Random<T> (
		T[,,] array
	)


**类型参数**

T : 数组中元素的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：**T[,,]**  
&nbsp;&nbsp;要随机排序的数组。  

**返回值**

&nbsp;&nbsp;类型：**T[,,]**  
&nbsp;&nbsp;要随机排序数组。  

## 备注 ##

采用下面的代码进行测试：int w = 2;int h = 2;int d = 3;int size = w * h * d;int[, ,] arr = new int[d, h, w];int[,] cnt = new int[size, size];for (int i = 0; i &lt; 240; i++){arr.Fill((z, y, x) =&gt; z * w * h + y * w + x);arr.Random();for (int j = 0; j &lt; size; j++) cnt[j, arr[j / (w * h), j / w % h, j % w]]++;}for (int i = 0; i &lt; size; i++){for (int j = 0; j &lt; size; j++) Console.Write("{0} ", cnt[i, j]);Console.WriteLine();}
