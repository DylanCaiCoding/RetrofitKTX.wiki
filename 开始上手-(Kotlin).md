Kotlin | [Java](https://github.com/DylanCaiCoding/RetrofitHelper/wiki/%E5%BC%80%E5%A7%8B%E4%B8%8A%E6%89%8B-(Java))

## 添加依赖

```gradle
dependencies {
  implementation 'com.github.DylanCaiCoding.RetrofitHelper:retrofithelper-core:2.0.0-alpha'
  kapt 'com.github.DylanCaiCoding.RetrofitHelper:retrofithelper-compiler:2.0.0-alpha'
  // 可选
  implementation 'com.github.DylanCaiCoding.RetrofitHelper:retrofithelper-coroutines:2.0.0-alpha'
  implementation 'com.github.DylanCaiCoding.RetrofitHelper:retrofithelper-rxjava:2.0.0-alpha'
  implementation 'com.github.DylanCaiCoding.RetrofitHelper:retrofithelper-autodispose:2.0.0-alpha'
}
```

## 初始化

初始化是非必要的，以下是可选的常用配置：

```kotlin
initRetrofit {
  debug(BuildConfig.DEBUG)
  addHeader("key", "value")
  cache(File(cacheDir, "response"), 10 * 1024 * 1024) { // 缓存策略
    if (!NetworkUtils.isAvailable()) {
      cacheControl { maxAge(1, TimeUnit.DAYS) } // 比如在网络不可用时取一天内的缓存
    } else {
      null
    }
  }
  addHttpLog { Log.d("http", it) }  // 开启了 debug 模式才会打印
  connectTimeout(15)
  writeTimeout(15)
  readTimeout(15)
  retryOnConnectionFailure(false)
  authenticator(authenticator)
  cookieJar(cookieJar)
  addInterceptor(interceptor)
  addNetworkInterceptor(networkInterceptor)
  addConverterFactory(FastJsonConverterFactory.create())
  addCallAdapterFactory(RxJava2CallAdapterFactory.create())
}
```

如果上述提供的常用配置方法还不满足需求，可以直接对 OkHttpClientBuilder 和 RetrofitBuilder 进行配置，比如：

```kotlin
initRetrofit {
  ...
  okHttpClientBuilder {
    sslSocketFactory(sslSocketFactory)
  }
  retrofitBuilder {
    validateEagerly(false)
  }
}
```