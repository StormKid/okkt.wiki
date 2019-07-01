### 1、直接请求
```kotlin
fun doPost(){
  Okkt.instance.Builder().setUrl("/part").postString(object:CallbackRule<String>{
            override suspend fun onSuccess(entity: String, flag: String) {
            }

            override suspend fun onFailed(error: String) {
            }

  })
}
```

### 2、对象请求
```kotlin
data class MyData(val msg:String, val data:Any , val code:Int)

fun doPost(){
  Okkt.instance.Builder().setUrl("/part").post(object:CallbackRule<MyData>{
            override suspend fun onSuccess(entity: MyData, flag: String) {
            }

            override suspend fun onFailed(error: String) {
            }

  })
}
```

### 3、表单请求
```kotlin
data class MyData(val msg:String, val data:Any , val code:Int)

fun doPost(){
  Okkt.instance.Builder().setUrl("/part").putBody(hashMapOf("id" to "xxx")).post(object:CallbackRule<MyData>{
            override suspend fun onSuccess(entity: MyData, flag: String) {
            }

            override suspend fun onFailed(error: String) {
            }

  })
}
```

### 4、application/json 请求
```kotlin
data class MyData(val msg:String, val data:Any , val code:Int)

fun doPost(){
  Okkt.instance.Builder().setUrl("/part").putBody(hashMapOf("id" to "xxx")).postJson(object:CallbackRule<MyData>{
            override suspend fun onSuccess(entity: MyData, flag: String) {
            }

            override suspend fun onFailed(error: String) {
            }

  })
}
```

### 5、自定义请求
