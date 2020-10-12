[Kotlin](https://github.com/DylanCaiCoding/RetrofitHelper/wiki/持久化-cookie-(Kotlin)) | Java

此功能的封装已从本库移除，不过代码仍有保留，可以依赖 [PersistentCookieJar](https://github.com/franmontiel/PersistentCookieJar) 库并拷贝 [PersistentCookie.kt](https://github.com/DylanCaiCoding/RetrofitHelper/blob/master/app/src/main/java/com/dylanc/retrofit/helper/sample/network/PersistentCookie.kt) 文件进行使用。

用法很简单，初始化时配置持久化 cookie，例如：

```java
RetrofitHelper.getDefault()
  .cookieJar(PersistentCookie.create(this))
  .init();
```

如果退出的时候想清理 cookie ，可以调用清理方法，例如：

```java
PersistentCookie.clear()
```