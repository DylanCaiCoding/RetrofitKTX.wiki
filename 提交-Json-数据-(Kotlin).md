Kotlin | [Java](https://github.com/DylanCaiCoding/RetrofitHelper/wiki/提交-Json-数据-(Java))

Retrofit 提交 Json 数据需要把请求方法的参数改成 RequestBody 并加上 `@Body` 注解，例如：

```kotlin
@Post("/user/login")
fun login(@Body requestBody: RequestBody): Single<ApiResponse<User>>
```

如果是想直接用键值对请求，可以用 jsonBodyOf 方法创建 RequestBody 对象，例如：

```kotlin
api.login(jsonBodyOf("username" to username, "pwd" to pwd)
  ...
```

如果已有请求的 Json 的实体类，例如：

```kotlin
data class UserForm(val username: String, val pwd: String)
```

那么可以将该类对象用 toJsonBody 方法转成 RequestBody 对象，例如：

```kotlin
val userForm = UserForm(username, pwd)
api.login(jsonBodyOf(userForm.toJsonBody())
  ...
```