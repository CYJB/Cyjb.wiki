# ArrayExt.Random&lt;T&gt; 方法 (T[,,]) #

将数组进行随机排序。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static T[,,] Random<T> (
		this T[,,] array
	)


**类型参数**

T : 数组中元素的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Random_T[,,])[,,]  
&nbsp;&nbsp;要进行随机排序的数组。

**返回值**  

&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Random_T[,,])[,,]  
&nbsp;&nbsp;已完成随机排序的数组。

## 备注 ##

应保证每个元素出现在每个位置的概率基本相同。采用下面的代码进行测试：

	int w = 2;
	int h = 2;
	int d = 3;
	int size = w * h * d;
	int[, ,] arr = new int[d, h, w];
	int[,] cnt = new int[size, size];
	for (int i = 0; i < 240; i++)
	{
		arr.Fill((z, y, x) => z * w * h + y * w + x);
		arr.Random();
		for (int j = 0; j < size; j++) cnt[j, arr[j / (w * h), j / w % h, j % w]]++;
	}
	for (int i = 0; i < size; i++)
	{
		for (int j = 0; j < size; j++) Console.Write("{0} ", cnt[i, j]);
		Console.WriteLine();
	}



## 请参见 ##

**参考**

 - [Random 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Random)
 - [ArrayExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
