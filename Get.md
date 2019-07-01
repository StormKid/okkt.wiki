### 1、直接请求
```kotlin
fun doGet(){
    Okkt.instance.Builder().setUrl("/part").getString(object:CallbackRule<String>{
            override suspend fun onSuccess(entity: String, flag: String) {
            }

            override suspend fun onFailed(error: String) {
            }

    })
}
```

### 2、对象请求
```kotlin
data class MyData(val msg:String,val data:Any,val code:Int)

fun doGet(){
    Okkt.instance.Builder().setUrl("/part").getString(object:CallbackRule<MyData>{
            override suspend fun onSuccess(entity: MyData, flag: String) {
            }

            override suspend fun onFailed(error: String) {
            }

    })
}
```

### 3、自定义请求
```kotlin


```