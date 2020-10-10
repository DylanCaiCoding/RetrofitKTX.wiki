[Kotlin](https://github.com/DylanCaiCoding/RetrofitHelper/wiki/%E5%BC%80%E5%A7%8B%E4%B8%8A%E6%89%8B-(Kotlin)) | Java

## 添加依赖


```gradle
dependencies {
  implementation 'com.dylanc:retrofit-helper-core:1.2.0-rc2'
  annotationProcessor 'com.dylanc:retrofit-helper-compiler:1.2.0-rc2'
  // 可选
  implementation 'com.dylanc:retrofit-helper-rxjava:1.2.0-rc2'
  implementation 'com.dylanc:retrofit-helper-coroutines:1.2.0-rc2'
}
```

## 初始化

初始化是非必要的，以下是可选的常用配置：

```java
RetrofitHelper.getDefault()
  .addHeader("key", "value")
  .cache(new File(getCacheDir(), "response"), 10 * 1024 * 1024,
      () -> new CacheControl.Builder().maxAge(10, TimeUnit.MINUTES).build())
  .connectTimeout(15)
  .writeTimeout(15)
  .readTimeout(15)
  .retryOnConnectionFailure(false)
  .authenticator(authenticator)
  .cookieJar(cookieJar)
  .addInterceptor(interceptor)
  .addNetworkInterceptor(networkInterceptor)
  .addConverterFactory(FastJsonConverterFactory.create())
  .addCallAdapterFactory(RxJava2CallAdapterFactory.create())
  .init();
```

如果上述提供的常用配置方法还不满足需求，可以配置 OkHttpClientBuilder 和 RetrofitBuilder 达到所需的效果，比如：

```java
RetrofitHelper.getDefault()
  // 其它配置
  .okHttpClientBuilder(builder -> {
    builder.sslSocketFactory(sslSocketFactory);
    return Unit.INSTANCE;
  })
  .retrofitBuilder(builder -> {
    builder.validateEagerly(false);
    return Unit.INSTANCE;
  })
  .init();
```