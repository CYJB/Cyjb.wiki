# Cyjb.Collections 命名空间 #

[Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections) 命名空间包含扩展的集合类，以及对现有集合类的扩展。

## 类 ##

 - [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) : 管理位值的压缩列表，该值表示为布尔值，其中 ``true`` 表示位是打开的 (1)，``false`` 表示位是关闭的 (0)。
 - [CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) : 表示特定于字符的集合，可以按字母顺序遍历集合。
 - [DictionaryExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.DictionaryExt) : 提供对 **IDictionary&lt;TKey, TValue&gt;** 的扩展方法。
 - [ListExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt) : 提供对 **IList&lt;T&gt;** 的扩展方法。
 - [ListStack&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListStack`1) : 表示同一任意类型的实例的大小可变的后进先出 (LIFO) 集合。该集合还允许使用索引访问堆栈中的元素。
 - [ListEqualityComparer&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListEqualityComparer`1) : 表示根据内容比较 **IList&lt;T&gt;** 集合的比较器。
 - [BitListEqualityComparer](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitListEqualityComparer) : 表示根据内容比较 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 集合的比较器。
 - [ArrayAdapter&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1) : 表示数组的一部分的列表。与 ArraySegment&lt;T&gt; 的区别就是其访问方式与普通的列表相同。

