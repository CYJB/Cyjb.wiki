# CommonExceptions 类
 

提供用于异常处理的辅助方法。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.CommonExceptions<br />
**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.2

## 语法

**C#**<br />
``` C#
public static class CommonExceptions
```

The CommonExceptions type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentCountOutOfRange">ArgumentCountOutOfRange</a></td><td>
返回计数超出范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentIndexOutOfRange">ArgumentIndexOutOfRange</a></td><td>
返回索引超出范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentMinMaxValue">ArgumentMinMaxValue</a></td><td>
返回参数上下界颠倒的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentMustBePositive">ArgumentMustBePositive</a></td><td>
返回参数小于等于零的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentNegative">ArgumentNegative</a></td><td>
返回参数小于零的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentOutOfRange_1">ArgumentOutOfRange(Object, String)</a></td><td>
返回参数超出范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentOutOfRange">ArgumentOutOfRange(Object, Object, Object, String)</a></td><td>
返回参数超出范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentWrongType_1">ArgumentWrongType(String)</a></td><td>
返回参数类型错误的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArgumentWrongType">ArgumentWrongType(Object, Type, String)</a></td><td>
返回参数类型错误的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArrayNonZeroLowerBound">ArrayNonZeroLowerBound</a></td><td>
返回数组下限不为 `0` 的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ArrayTooSmall">ArrayTooSmall</a></td><td>
返回目标数组太小而不能复制集合的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CannotCastNullToValueType">CannotCastNullToValueType</a></td><td>
返回 `null` 不能转换为值类型的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CheckArgumentNull__1">CheckArgumentNull(T)</a></td><td>
检查指定参数的值，如果为 `null` 则抛出相应异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CheckArrayElemenetNull__1">CheckArrayElemenetNull(T)</a></td><td>
检查指定的数组，如果为 `null`、长度为零或包含为 `null` 的元素则抛出相应异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CheckCollectionEmpty">CheckCollectionEmpty</a></td><td>
检查指定的集合，如果长度为零则抛出相应异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CheckDelegateType">CheckDelegateType(Type)</a></td><td>
检查指定类型是否是委托类型，如果不是则抛出相应异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CheckDelegateType_1">CheckDelegateType(Type, String)</a></td><td>
检查指定类型是否是委托类型，如果不是则抛出相应异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CheckEnumType">CheckEnumType(Type)</a></td><td>
检查指定类型是否是枚举类型，如果不是则抛出相应异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CheckEnumType_1">CheckEnumType(Type, String)</a></td><td>
检查指定类型是否是枚举类型，如果不是则抛出相应异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CheckSimplyArray">CheckSimplyArray</a></td><td>
检查指定的数组，如果为 `null`，或者不是下限为零的一维数组则抛出相应异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CollectionCountDiffer">CollectionCountDiffer</a></td><td>
返回集合长度与当前集合不同的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_CollectionItemCompareFailed">CollectionItemCompareFailed</a></td><td>
返回无法比较集合元素的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_ExtraJunkAtEnd">ExtraJunkAtEnd</a></td><td>
返回字符串末尾有其它无法分析的字符的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_InvalidCast">InvalidCast()</a></td><td>
返回一种类型不能转换为另一种类型的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_InvalidCast_1">InvalidCast(Type, Type)</a></td><td>
返回一种类型不能转换为另一种类型的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_InvalidElementType">InvalidElementType()</a></td><td>
返回目标元素类型与集合项的类型不兼容的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_InvalidElementType_1">InvalidElementType(Exception)</a></td><td>
返回目标元素类型与集合项的类型不兼容的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_InvalidThreshold">InvalidThreshold</a></td><td>
返回阈值超出范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_MethodNotSupported">MethodNotSupported</a></td><td>
返回方法不支持的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_MultidimensionalArrayNotSupported">MultidimensionalArrayNotSupported</a></td><td>
返回多维数组不被支持的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_MustBeDelegate">MustBeDelegate(String)</a></td><td>
返回类型必须从委托派生的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_MustBeDelegate_1">MustBeDelegate(Type, String)</a></td><td>
返回类型必须从委托派生的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_MustBeEnum">MustBeEnum(String)</a></td><td>
返回必须是枚举类型的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_MustBeEnum_1">MustBeEnum(Type, String)</a></td><td>
返回必须是枚举类型的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_MustContainValidInfo">MustContainValidInfo</a></td><td>
返回字符串不包含可用信息的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_NegativeUnsigned">NegativeUnsigned</a></td><td>
返回无符号数的字符串包含负号的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_NoParsibleDigits">NoParsibleDigits</a></td><td>
返回找不到可识别的数字的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_OverflowByte">OverflowByte</a></td><td>
返回值超出 <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank" rel="noopener noreferrer">Byte</a> 范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_OverflowInt16">OverflowInt16</a></td><td>
返回值超出 <a href="https://docs.microsoft.com/dotnet/api/system.int16" target="_blank" rel="noopener noreferrer">Int16</a> 范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_OverflowInt32">OverflowInt32</a></td><td>
返回值超出 <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a> 范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_OverflowInt64">OverflowInt64</a></td><td>
返回值超出 <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank" rel="noopener noreferrer">Int64</a> 范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_OverflowSByte">OverflowSByte</a></td><td>
返回值超出 <a href="https://docs.microsoft.com/dotnet/api/system.sbyte" target="_blank" rel="noopener noreferrer">SByte</a> 范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_OverflowUInt16">OverflowUInt16</a></td><td>
返回值超出 <a href="https://docs.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a> 范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_OverflowUInt32">OverflowUInt32</a></td><td>
返回值超出 <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">UInt32</a> 范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_OverflowUInt64">OverflowUInt64</a></td><td>
返回值超出 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 范围的异常。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_CommonExceptions_StreamClosed">StreamClosed</a></td><td>
返回流已关闭的异常。</td></tr></table>&nbsp;
<a href="#commonexceptions-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb">Cyjb 命名空间</a><br />