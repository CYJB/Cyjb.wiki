# ArrayUtil.Suffle(*T*) 方法 (*T*[,])
 

将数组进行随机排序。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static T[,,] Suffle<T>(
	this T[,,] array
)

```


#### 参数
&nbsp;<dl><dt>array</dt><dd>Type: *T*[,]<br />要进行随机排序的数组。</dd></dl>

#### 类型参数
&nbsp;<dl><dt>T</dt><dd>数组中元素的类型。</dd></dl>

#### 返回值
Type: *T*[,]<br />已完成随机排序的数组。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*array* 为`null`。</td></tr></table>

## Remarks
应保证每个元素出现在每个位置的概率基本相同。 采用下面的代码进行测试： 
```
int w = 2;
            int h = 2;
            int d = 3;
            int size = w * h * d;
            int[, ,] arr = new int[d, h, w];
            int[,] cnt = new int[size, size];
            for (int i = 0; i < 240; i++)
            {
                arr.Fill((z, y, x) => z * w * h + y * w + x).Suffle();
                for (int j = 0; j < size; j++) cnt[j, arr[j / (w * h), j / w % h, j % w]]++;
            }
            for (int i = 0; i < size; i++)
            {
                for (int j = 0; j < size; j++) Console.Write("{0} ", cnt[i, j]);
                Console.WriteLine();
            }
```


## 参见


#### Reference
<a href="T_Cyjb_ArrayUtil">ArrayUtil 类</a><br /><a href="Overload_Cyjb_ArrayUtil_Suffle">Suffle 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />