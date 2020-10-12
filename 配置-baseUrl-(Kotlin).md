Kotlin | [Java](https://github.com/DylanCaiCoding/RetrofitHelper/wiki/配置-baseUrl-(Java))

## 默认域名

用注解 `@BaseUrl` 配置默认域名，例如：

```kotlin
@BaseUrl
const val BASE_URL = "https://www.wanandroid.com/"
```

## 测试域名

用注解 `@DebugUrl` 配置测试域名，并在初始化时配置了 debug 才会生效，不然会使用默认地址。例如：

```kotlin
@DebugUrl
const val DEBUG_URL = "http://192.168.1.3"
```

```kotlin
initRetrofit {
  debug(BuildConfig.DEBUG)
  ...
}
```

## 多域名

在接口类增加 `@ApiUrl` 注解来修改该类请求的 baseUrl，例如：

```kotlin
@ApiUrl("https://gank.io")
interface GankApi{
  @GET("/api/today")
  fun getTodayList(): Single<String>
}
```

## 动态域名

在运行时请求的 baseUrl 会变，这个需求相对较少，通常只是不同域名，不需要运行时改变。所以本库将该功能移除了，但是代码仍有保留，有需要可以拷贝 [DomainsInterceptor](https://github.com/DylanCaiCoding/RetrofitHelper/blob/master/app/src/main/java/com/dylanc/retrofit/helper/sample/network/DomainsInterceptor.kt) 文件来使用。

接下来讲下用法，创建一个 map 来管理动态的地址，用代号+地址的方式保存，例如：

```kotlin
val domains = mutableMapOf("wanandroid" to "https://www.wanandroid.com")
```

初始化时调用 putDomains 方法，传入该 map，例如：

```kotlin
initRetrofit {
  ...
  okHttpClientBuilder {
    putDomains(domains)
  }
}
```

在请求的方法增加一个 `DOMAIN_HEADER` + 代号的 header，例如：

```kotlin
@Headers(DOMAIN_HEADER + "wanandroid")
@GET("/article/list/{page}/json")
fun geArticleList(@Path(value = "page") page: Int): Single<String>
```

上述的完成后，该请求的 baseUrl 就会使用代号所对应的地址，那么我们只需修改 map 的值，即可做到动态域名。例如：

```kotlin
domains["wanandroid"] = "https://www.wanandroid2.com"
```
