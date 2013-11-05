# HttpWebClient 类 #

提供使用 HTTP 协议将数据发送到由 URI 标识的资源及从这样的资源接收数据的常用方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[System.MarshalByRefObject](http://msdn2.microsoft.com/zh-CN/library/w4302s1f)
 - &nbsp;&nbsp;&nbsp;&nbsp;[System.ComponentModel.Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)
 - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[System.Net.WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)
 - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Cyjb.Net.HttpWebClient](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient)

**命名空间：** [Cyjb.Net](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public sealed class HttpWebClient : WebClient, IComponent, IDisposable

**HttpWebClient** 类公开以下成员。

## 构造函数 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[HttpWebClient()](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient..ctor)
&nbsp; 
初始化 [HttpWebClient](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient) 类的新实例。


## 属性 ##

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Accept](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient.Accept)
&nbsp; 
获取或设置 ``Accept`` HTTP 标头的值。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[AllowAutoRedirect](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient.AllowAutoRedirect)
&nbsp; 
获取或设置一个值，该值指示请求是否应跟随重定向响应。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[AllowReadStreamBuffering](http://msdn2.microsoft.com/zh-CN/library/cc672238)
&nbsp; 
获取或设置一个值，该值指示是否对从某一 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh) 实例的 Internet 资源读取的数据进行缓冲处理。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[AllowWriteStreamBuffering](http://msdn2.microsoft.com/zh-CN/library/ff382809)
&nbsp; 
获取或设置一个值，该值指示是否对写入到 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh) 实例的 Internet 资源的数据进行缓冲处理。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[BaseAddress](http://msdn2.microsoft.com/zh-CN/library/6b87zh7k)
&nbsp; 
获取或设置 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh) 发出请求的基 URI。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[CachePolicy](http://msdn2.microsoft.com/zh-CN/library/ms144251)
&nbsp; 
对于此 WebClient 实例使用 [WebRequest](http://msdn2.microsoft.com/zh-CN/library/5t9y35bd) 对象获得的任何资源，获取或设置应用程序的缓存策略。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[CanRaiseEvents](http://msdn2.microsoft.com/zh-CN/library/w2kf6w79)
&nbsp; 
获取一个指示组件是否可以引发事件的值。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Container](http://msdn2.microsoft.com/zh-CN/library/3c1xtx35)
&nbsp; 
获取 [IContainer](http://msdn2.microsoft.com/zh-CN/library/z7xdfy67)，它包含 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Cookies](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient.Cookies)
&nbsp; 
获取或设置与 HTTP 请求关联的 cookie。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Credentials](http://msdn2.microsoft.com/zh-CN/library/e2w99hxh)
&nbsp; 
获取或设置发送到主机并用于对请求进行身份验证的网络凭据。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[DesignMode](http://msdn2.microsoft.com/zh-CN/library/c58hb4bw)
&nbsp; 
获取一个值，用以指示 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce) 当前是否处于设计模式。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Encoding](http://msdn2.microsoft.com/zh-CN/library/f966yh0x)
&nbsp; 
获取和设置用于上载和下载字符串的 [Encoding](http://msdn2.microsoft.com/zh-CN/library/86hf4sb8)。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的属性](http://i.msdn.microsoft.com/dynimg/IC100399.gif)
&nbsp; 
[Events](http://msdn2.microsoft.com/zh-CN/library/xe4ht2sc)
&nbsp; 
获取附加到此 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce) 的事件处理程序的列表。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Headers](http://msdn2.microsoft.com/zh-CN/library/adkbwbft)
&nbsp; 
获取或设置与请求关联的标头名称/值对集合。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[IsBusy](http://msdn2.microsoft.com/zh-CN/library/ms144252)
&nbsp; 
了解是否存在进行中的 Web 请求。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[KeepAlive](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient.KeepAlive)
&nbsp; 
获取或设置一个值，该值指示是否与 Internet 资源建立持久性连接。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Proxy](http://msdn2.microsoft.com/zh-CN/library/x3d290zs)
&nbsp; 
获取或设置此 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh) 对象使用的代理。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[QueryString](http://msdn2.microsoft.com/zh-CN/library/67ks6206)
&nbsp; 
获取或设置与请求关联的查询名称/值对集合。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[ResponseHeaders](http://msdn2.microsoft.com/zh-CN/library/sceys10b)
&nbsp; 
获取与响应关联的标头名称/值对集合。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Site](http://msdn2.microsoft.com/zh-CN/library/1fycyexx)
&nbsp; 
获取或设置 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce) 的 [ISite](http://msdn2.microsoft.com/zh-CN/library/bafktt51)。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[Timeout](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient.Timeout)
&nbsp; 
获取或设置发送 HTTP 请求的超时值（以毫秒为单位）。


![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[UseDefaultCredentials](http://msdn2.microsoft.com/zh-CN/library/5d2tesdk)
&nbsp; 
获取或设置 [Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50) 值，该值控制 [DefaultCredentials](http://msdn2.microsoft.com/zh-CN/library/sdy7b4k3) 是否随请求一起发送。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共属性](http://i.msdn.microsoft.com/dynimg/IC74937.gif)
&nbsp; 
[UserAgent](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient.UserAgent)
&nbsp; 
获取或设置 ``User-agent`` HTTP 标头的值。


## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CancelAsync](http://msdn2.microsoft.com/zh-CN/library/ywy8z5z5)
&nbsp; 
取消一个挂起的异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[CreateObjRef](http://msdn2.microsoft.com/zh-CN/library/2ch65xad)
&nbsp; 
创建一个对象，该对象包含生成用于与远程对象进行通信的代理所需的全部相关信息。
（继承自 [MarshalByRefObject](http://msdn2.microsoft.com/zh-CN/library/w4302s1f)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Dispose](http://msdn2.microsoft.com/zh-CN/library/3cc9y48w)
&nbsp; 
释放由 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce) 使用的所有资源。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Dispose(bool)](http://msdn2.microsoft.com/zh-CN/library/d9yzd5cx)
&nbsp; 
释放由 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce) 占用的非托管资源，还可以另外再释放托管资源。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadData(string)](http://msdn2.microsoft.com/zh-CN/library/xz398a3f)
&nbsp; 
以 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组形式通过指定的 URI 下载资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadData(Uri)](http://msdn2.microsoft.com/zh-CN/library/ms144188)
&nbsp; 
以 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组形式通过指定的 URI 下载资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadDataAsync(Uri)](http://msdn2.microsoft.com/zh-CN/library/ms144190)
&nbsp; 
以 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组形式下载指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadDataAsync(Uri, object)](http://msdn2.microsoft.com/zh-CN/library/ms144191)
&nbsp; 
以 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组形式下载指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadDataTaskAsync(string)](http://msdn2.microsoft.com/zh-CN/library/hh138334)
&nbsp; 
使用任务对象从指定 URI 中将资源作为 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组下载以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadDataTaskAsync(Uri)](http://msdn2.microsoft.com/zh-CN/library/hh159275)
&nbsp; 
使用任务对象从指定 URI 中将资源作为 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组下载以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadFile(string, string)](http://msdn2.microsoft.com/zh-CN/library/ez801hhe)
&nbsp; 
将具有指定 URI 的资源下载到本地文件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadFile(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/ms144194)
&nbsp; 
将具有指定 URI 的资源下载到本地文件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadFileAsync(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/ms144196)
&nbsp; 
将具有指定 URI 的资源下载到本地文件。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadFileAsync(Uri, string, object)](http://msdn2.microsoft.com/zh-CN/library/ms144197)
&nbsp; 
将具有指定 URI 的资源下载到本地文件。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadFileTaskAsync(string, string)](http://msdn2.microsoft.com/zh-CN/library/hh159424)
&nbsp; 
使用任务对象将指定资源下载到本地文件以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadFileTaskAsync(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/hh193917)
&nbsp; 
使用任务对象将指定资源下载到本地文件以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadString(string)](http://msdn2.microsoft.com/zh-CN/library/fhd1f0sw)
&nbsp; 
以 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 形式下载请求的资源。 以包含 URI 的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 的形式指定要下载的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadString(Uri)](http://msdn2.microsoft.com/zh-CN/library/ms144200)
&nbsp; 
以 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 形式下载请求的资源。 以 [Uri](http://msdn2.microsoft.com/zh-CN/library/txt7706a) 形式指定要下载的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadStringAsync(Uri)](http://msdn2.microsoft.com/zh-CN/library/ms144202)
&nbsp; 
下载以 [Uri](http://msdn2.microsoft.com/zh-CN/library/txt7706a) 形式指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadStringAsync(Uri, object)](http://msdn2.microsoft.com/zh-CN/library/ms144203)
&nbsp; 
将指定的字符串下载到指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadStringTaskAsync(string)](http://msdn2.microsoft.com/zh-CN/library/hh138332)
&nbsp; 
使用任务对象从指定 URI 中将资源作为 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 下载以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[DownloadStringTaskAsync(Uri)](http://msdn2.microsoft.com/zh-CN/library/hh194294)
&nbsp; 
使用任务对象从指定 URI 中将资源作为 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 下载以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[Equals](http://msdn2.microsoft.com/zh-CN/library/bsc2ak47)
&nbsp; 
确定指定的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 是否等于当前的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[Finalize](http://msdn2.microsoft.com/zh-CN/library/az5741fh)
&nbsp; 
在通过垃圾回收将 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce) 回收之前，释放非托管资源并执行其他清理操作。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetHashCode](http://msdn2.microsoft.com/zh-CN/library/zdee4b3y)
&nbsp; 
用作特定类型的哈希函数。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetLifetimeService](http://msdn2.microsoft.com/zh-CN/library/c6y7316f)
&nbsp; 
检索控制此实例的生存期策略的当前生存期服务对象。
（继承自 [MarshalByRefObject](http://msdn2.microsoft.com/zh-CN/library/w4302s1f)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetService](http://msdn2.microsoft.com/zh-CN/library/6szz9afc)
&nbsp; 
返回一个对象，该对象表示由 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce) 或它的 [Container](http://msdn2.microsoft.com/zh-CN/library/bxa2xz9d) 提供的服务。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[GetType](http://msdn2.microsoft.com/zh-CN/library/dfwy45w9)
&nbsp; 
获取当前实例的 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetWebRequest](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net.HttpWebClient.GetWebRequest)
&nbsp; 
为指定资源返回一个 [WebRequest](http://msdn2.microsoft.com/zh-CN/library/5t9y35bd) 对象。
（重写 [WebClient.GetWebRequest(Uri)](http://msdn2.microsoft.com/zh-CN/library/w1ss5ysw)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetWebResponse(WebRequest)](http://msdn2.microsoft.com/zh-CN/library/a3xa6ys0)
&nbsp; 
返回指定 [WebRequest](http://msdn2.microsoft.com/zh-CN/library/5t9y35bd) 的 [WebResponse](http://msdn2.microsoft.com/zh-CN/library/6877ayz6)。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[GetWebResponse(WebRequest, IAsyncResult)](http://msdn2.microsoft.com/zh-CN/library/c2xze5ez)
&nbsp; 
使用指定的 [IAsyncResult](http://msdn2.microsoft.com/zh-CN/library/ft8a6455) 获取对指定 [WebRequest](http://msdn2.microsoft.com/zh-CN/library/5t9y35bd) 的 [WebResponse](http://msdn2.microsoft.com/zh-CN/library/6877ayz6)。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[InitializeLifetimeService](http://msdn2.microsoft.com/zh-CN/library/zwt5tzck)
&nbsp; 
获取控制此实例的生存期策略的生存期服务对象。
（继承自 [MarshalByRefObject](http://msdn2.microsoft.com/zh-CN/library/w4302s1f)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone](http://msdn2.microsoft.com/zh-CN/library/57ctke0a)
&nbsp; 
创建当前 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b) 的浅表副本。
（继承自 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[MemberwiseClone(bool)](http://msdn2.microsoft.com/zh-CN/library/ms131262)
&nbsp; 
创建当前 [MarshalByRefObject](http://msdn2.microsoft.com/zh-CN/library/w4302s1f) 对象的浅表副本。
（继承自 [MarshalByRefObject](http://msdn2.microsoft.com/zh-CN/library/w4302s1f)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnDownloadDataCompleted](http://msdn2.microsoft.com/zh-CN/library/b1wx3ze0)
&nbsp; 
引发 [DownloadDataCompleted](http://msdn2.microsoft.com/zh-CN/library/y1hfft6t) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnDownloadFileCompleted](http://msdn2.microsoft.com/zh-CN/library/1f26kx48)
&nbsp; 
引发 [DownloadFileCompleted](http://msdn2.microsoft.com/zh-CN/library/ykt0bxbh) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnDownloadProgressChanged](http://msdn2.microsoft.com/zh-CN/library/ms144206)
&nbsp; 
引发 [DownloadProgressChanged](http://msdn2.microsoft.com/zh-CN/library/b0a1z78f) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnDownloadStringCompleted](http://msdn2.microsoft.com/zh-CN/library/k65cs4ds)
&nbsp; 
引发 [DownloadStringCompleted](http://msdn2.microsoft.com/zh-CN/library/5dahx7sb) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnOpenReadCompleted](http://msdn2.microsoft.com/zh-CN/library/45b09kax)
&nbsp; 
引发 [OpenReadCompleted](http://msdn2.microsoft.com/zh-CN/library/45cedsd2) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnOpenWriteCompleted](http://msdn2.microsoft.com/zh-CN/library/bkkyfh37)
&nbsp; 
引发 [OpenWriteCompleted](http://msdn2.microsoft.com/zh-CN/library/c938k268) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnUploadDataCompleted](http://msdn2.microsoft.com/zh-CN/library/ft5x46b3)
&nbsp; 
引发 [UploadDataCompleted](http://msdn2.microsoft.com/zh-CN/library/5ey9b4d6) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnUploadFileCompleted](http://msdn2.microsoft.com/zh-CN/library/w42xh32c)
&nbsp; 
引发 [UploadFileCompleted](http://msdn2.microsoft.com/zh-CN/library/9bc6ytsf) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnUploadProgressChanged](http://msdn2.microsoft.com/zh-CN/library/ms144207)
&nbsp; 
引发 [UploadProgressChanged](http://msdn2.microsoft.com/zh-CN/library/fca9chyy) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnUploadStringCompleted](http://msdn2.microsoft.com/zh-CN/library/8320hfcs)
&nbsp; 
引发 [UploadStringCompleted](http://msdn2.microsoft.com/zh-CN/library/3hda923x) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnUploadValuesCompleted](http://msdn2.microsoft.com/zh-CN/library/thaka0z5)
&nbsp; 
引发 [UploadValuesCompleted](http://msdn2.microsoft.com/zh-CN/library/1xdkzb85) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![受保护的方法](http://i.msdn.microsoft.com/dynimg/IC155188.gif)
&nbsp; 
[OnWriteStreamClosed](http://msdn2.microsoft.com/zh-CN/library/cc838517)
&nbsp; 
引发 [WriteStreamClosed](http://msdn2.microsoft.com/zh-CN/library/cc838551) 事件。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenRead(string)](http://msdn2.microsoft.com/zh-CN/library/781fwaz8)
&nbsp; 
为从具有 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 指定的 URI 的资源下载的数据打开一个可读的流。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenRead(Uri)](http://msdn2.microsoft.com/zh-CN/library/ms144209)
&nbsp; 
为从具有 [Uri](http://msdn2.microsoft.com/zh-CN/library/txt7706a) 指定的 URI 的资源下载的数据打开一个可读的流
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenReadAsync(Uri)](http://msdn2.microsoft.com/zh-CN/library/ms144211)
&nbsp; 
打开包含指定资源的可读流。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenReadAsync(Uri, object)](http://msdn2.microsoft.com/zh-CN/library/ms144212)
&nbsp; 
打开包含指定资源的可读流。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenReadTaskAsync(string)](http://msdn2.microsoft.com/zh-CN/library/hh159420)
&nbsp; 
使用任务对象打开包含指定资源的可读流以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenReadTaskAsync(Uri)](http://msdn2.microsoft.com/zh-CN/library/hh138335)
&nbsp; 
使用任务对象打开包含指定资源的可读流以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWrite(string)](http://msdn2.microsoft.com/zh-CN/library/3t27yce3)
&nbsp; 
打开一个流以将数据写入指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWrite(string, string)](http://msdn2.microsoft.com/zh-CN/library/0a7f52z4)
&nbsp; 
打开一个流以使用指定的方法向指定的资源写入数据。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWrite(Uri)](http://msdn2.microsoft.com/zh-CN/library/ms144214)
&nbsp; 
打开一个流以将数据写入指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWrite(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/ms144215)
&nbsp; 
打开一个流以使用指定的方法将数据写入指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWriteAsync(Uri)](http://msdn2.microsoft.com/zh-CN/library/ms144217)
&nbsp; 
打开一个流以将数据写入指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWriteAsync(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/ms144218)
&nbsp; 
打开一个流以将数据写入指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWriteAsync(Uri, string, object)](http://msdn2.microsoft.com/zh-CN/library/ms144219)
&nbsp; 
打开一个流以使用指定的方法向指定的资源写入数据。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWriteTaskAsync(string)](http://msdn2.microsoft.com/zh-CN/library/hh159557)
&nbsp; 
使用任务对象打开用于将数据写入指定资源的流以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWriteTaskAsync(string, string)](http://msdn2.microsoft.com/zh-CN/library/hh194289)
&nbsp; 
使用任务对象打开用于将数据写入指定资源的流以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWriteTaskAsync(Uri)](http://msdn2.microsoft.com/zh-CN/library/hh159290)
&nbsp; 
使用任务对象打开用于将数据写入指定资源的流以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[OpenWriteTaskAsync(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/hh159307)
&nbsp; 
使用任务对象打开用于将数据写入指定资源的流以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[ToString](http://msdn2.microsoft.com/zh-CN/library/z819d1t5)
&nbsp; 
返回包含 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce) 的名称的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)（如果有）。 不应重写此方法。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadData(string, string, byte[])](http://msdn2.microsoft.com/zh-CN/library/ktfa4fek)
&nbsp; 
使用指定的方法将数据缓冲区上载到指定资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadData(string, byte[])](http://msdn2.microsoft.com/zh-CN/library/tdbbwh0a)
&nbsp; 
将数据缓冲区上载到由 URI 标识的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadData(Uri, string, byte[])](http://msdn2.microsoft.com/zh-CN/library/ms144223)
&nbsp; 
使用指定的方法将数据缓冲区上载到指定资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadData(Uri, byte[])](http://msdn2.microsoft.com/zh-CN/library/ms144221)
&nbsp; 
将数据缓冲区上载到由 URI 标识的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadDataAsync(Uri, string, byte[])](http://msdn2.microsoft.com/zh-CN/library/ms144226)
&nbsp; 
使用指定的方法将数据缓冲区上载到由 URI 标识的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadDataAsync(Uri, string, byte[], object)](http://msdn2.microsoft.com/zh-CN/library/ms144227)
&nbsp; 
使用指定的方法和标识标记将数据缓冲区上载到由 URI 标识的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadDataAsync(Uri, byte[])](http://msdn2.microsoft.com/zh-CN/library/ms144225)
&nbsp; 
使用 POST 方法将数据缓冲区上载到由 URI 标识的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadDataTaskAsync(string, string, byte[])](http://msdn2.microsoft.com/zh-CN/library/hh138382)
&nbsp; 
用任务对象将包含 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组的数据缓冲区上载到指定 URI 以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadDataTaskAsync(string, byte[])](http://msdn2.microsoft.com/zh-CN/library/hh193934)
&nbsp; 
用任务对象将包含 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组的数据缓冲区上载到指定 URI 以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadDataTaskAsync(Uri, string, byte[])](http://msdn2.microsoft.com/zh-CN/library/hh159561)
&nbsp; 
用任务对象将包含 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组的数据缓冲区上载到指定 URI 以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadDataTaskAsync(Uri, byte[])](http://msdn2.microsoft.com/zh-CN/library/hh138525)
&nbsp; 
用任务对象将包含 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 数组的数据缓冲区上载到指定 URI 以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFile(string, string)](http://msdn2.microsoft.com/zh-CN/library/36s52zhs)
&nbsp; 
将指定的本地文件上载到具有指定 URI 的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFile(string, string, string)](http://msdn2.microsoft.com/zh-CN/library/esst63h0)
&nbsp; 
使用指定的方法将指定的本地文件上载到指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFile(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/ms144229)
&nbsp; 
将指定的本地文件上载到具有指定 URI 的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFile(Uri, string, string)](http://msdn2.microsoft.com/zh-CN/library/ms144230)
&nbsp; 
使用指定的方法将指定的本地文件上载到指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFileAsync(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/ms144232)
&nbsp; 
使用 POST 方法将指定的本地文件上载到指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFileAsync(Uri, string, string)](http://msdn2.microsoft.com/zh-CN/library/ms144233)
&nbsp; 
使用 POST 方法将指定的本地文件上载到指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFileAsync(Uri, string, string, object)](http://msdn2.microsoft.com/zh-CN/library/ms144234)
&nbsp; 
使用 POST 方法将指定的本地文件上载到指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFileTaskAsync(string, string)](http://msdn2.microsoft.com/zh-CN/library/hh194005)
&nbsp; 
使用任务对象将指定本地文件上载到资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFileTaskAsync(string, string, string)](http://msdn2.microsoft.com/zh-CN/library/hh193921)
&nbsp; 
使用任务对象将指定本地文件上载到资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFileTaskAsync(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/hh194308)
&nbsp; 
使用任务对象将指定本地文件上载到资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadFileTaskAsync(Uri, string, string)](http://msdn2.microsoft.com/zh-CN/library/hh138336)
&nbsp; 
使用任务对象将指定本地文件上载到资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadString(string, string)](http://msdn2.microsoft.com/zh-CN/library/0645045y)
&nbsp; 
使用 POST 方法将指定的字符串上载到指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadString(string, string, string)](http://msdn2.microsoft.com/zh-CN/library/d0d3595k)
&nbsp; 
使用指定的方法将指定的字符串上载到指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadString(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/ms144236)
&nbsp; 
使用 POST 方法将指定的字符串上载到指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadString(Uri, string, string)](http://msdn2.microsoft.com/zh-CN/library/ms144237)
&nbsp; 
使用指定的方法将指定的字符串上载到指定的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadStringAsync(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/ms144239)
&nbsp; 
将指定的字符串上载到指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadStringAsync(Uri, string, string)](http://msdn2.microsoft.com/zh-CN/library/ms144240)
&nbsp; 
将指定的字符串上载到指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadStringAsync(Uri, string, string, object)](http://msdn2.microsoft.com/zh-CN/library/ms144241)
&nbsp; 
将指定的字符串上载到指定的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadStringTaskAsync(string, string)](http://msdn2.microsoft.com/zh-CN/library/hh193920)
&nbsp; 
使用任务对象将指定字符串上载到指定资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadStringTaskAsync(string, string, string)](http://msdn2.microsoft.com/zh-CN/library/hh159423)
&nbsp; 
使用任务对象将指定字符串上载到指定资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadStringTaskAsync(Uri, string)](http://msdn2.microsoft.com/zh-CN/library/hh194309)
&nbsp; 
使用任务对象将指定字符串上载到指定资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadStringTaskAsync(Uri, string, string)](http://msdn2.microsoft.com/zh-CN/library/hh138531)
&nbsp; 
使用任务对象将指定字符串上载到指定资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValues(string, string, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/900ted1f)
&nbsp; 
使用指定的方法将指定的名称/值集合上载到指定的 URI 所标识的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValues(string, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/9w7b4fz7)
&nbsp; 
将指定的名称/值集合上载到指定的 URI 所标识的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValues(Uri, string, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/ms144244)
&nbsp; 
使用指定的方法将指定的名称/值集合上载到指定的 URI 所标识的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValues(Uri, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/ms144243)
&nbsp; 
将指定的名称/值集合上载到指定的 URI 所标识的资源。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValuesAsync(Uri, string, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/ms144247)
&nbsp; 
使用指定的方法将指定的名称/值集合中的数据上载到由指定的 URI 标识的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValuesAsync(Uri, string, NameValueCollection, object)](http://msdn2.microsoft.com/zh-CN/library/ms144248)
&nbsp; 
使用指定的方法将指定的名称/值集合中的数据上载到由指定的 URI 标识的资源。 此方法不会阻止调用线程，并允许调用方将对象传递给操作完成时所调用的方法。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValuesAsync(Uri, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/ms144246)
&nbsp; 
将指定的名称/值集合中的数据上载到由指定的 URI 标识的资源。 此方法不会阻止调用线程。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValuesTaskAsync(string, string, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/hh485749)
&nbsp; 
使用任务对象将指定的名称/值集合上载到由指定 URI 标识的资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValuesTaskAsync(string, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/hh472354)
&nbsp; 
使用任务对象将指定的名称/值集合上载到由指定 URI 标识的资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValuesTaskAsync(Uri, string, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/hh472286)
&nbsp; 
使用任务对象将指定的名称/值集合上载到由指定 URI 标识的资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
&nbsp; 
[UploadValuesTaskAsync(Uri, NameValueCollection)](http://msdn2.microsoft.com/zh-CN/library/hh472287)
&nbsp; 
使用任务对象将指定的名称/值集合上载到由指定 URI 标识的资源以作为异步操作。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

## 事件 ##

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[Disposed](http://msdn2.microsoft.com/zh-CN/library/adz0f023)
&nbsp; 
当通过调用 [Dispose](http://msdn2.microsoft.com/zh-CN/library/3cc9y48w) 方法释放组件时发生。
（继承自 [Component](http://msdn2.microsoft.com/zh-CN/library/9wbadbce)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[DownloadDataCompleted](http://msdn2.microsoft.com/zh-CN/library/y1hfft6t)
&nbsp; 
在异步数据下载操作完成时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[DownloadFileCompleted](http://msdn2.microsoft.com/zh-CN/library/ykt0bxbh)
&nbsp; 
在异步文件下载操作完成时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[DownloadProgressChanged](http://msdn2.microsoft.com/zh-CN/library/b0a1z78f)
&nbsp; 
在异步下载操作成功传输部分或全部数据后发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[DownloadStringCompleted](http://msdn2.microsoft.com/zh-CN/library/5dahx7sb)
&nbsp; 
在异步资源下载操作完成时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[OpenReadCompleted](http://msdn2.microsoft.com/zh-CN/library/45cedsd2)
&nbsp; 
在以下异步操作完成时发生，该操作打开包含某个资源的流。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[OpenWriteCompleted](http://msdn2.microsoft.com/zh-CN/library/c938k268)
&nbsp; 
在打开流以将数据写入资源的异步操作完成时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[UploadDataCompleted](http://msdn2.microsoft.com/zh-CN/library/5ey9b4d6)
&nbsp; 
在异步数据上载操作完成时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[UploadFileCompleted](http://msdn2.microsoft.com/zh-CN/library/9bc6ytsf)
&nbsp; 
在异步文件上载操作完成时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[UploadProgressChanged](http://msdn2.microsoft.com/zh-CN/library/fca9chyy)
&nbsp; 
在异步上载操作成功转换部分或全部数据后发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[UploadStringCompleted](http://msdn2.microsoft.com/zh-CN/library/3hda923x)
&nbsp; 
在异步字符串上载操作完成时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[UploadValuesCompleted](http://msdn2.microsoft.com/zh-CN/library/1xdkzb85)
&nbsp; 
在名称/值集合的异步上载完成时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

![公共事件](http://i.msdn.microsoft.com/dynimg/IC90369.gif)
&nbsp; 
[WriteStreamClosed](http://msdn2.microsoft.com/zh-CN/library/cc838551)
&nbsp; 
在使用写入流将数据写入资源的异步操作结束时发生。
（继承自 [WebClient](http://msdn2.microsoft.com/zh-CN/library/tt0f69eh)）

## 备注 ##

添加了对 cookie 和一些 HTTP 标头的支持。

## 请参见 ##

**参考**

 - [Cyjb.Net 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Net)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
