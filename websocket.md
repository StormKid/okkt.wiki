## 1.0.8新增
### 1、初始化：
```kotlin
     OkWebsocket.instance.Config().setTimeOut(15000L).showLog(true)
```
> **说明：此两项为了开发的合理性，必须初始化两个方法，不然主动会抛异常。**

### 2、初始化并处理回调：
```kotlin
     private val url = "ws://xxxxx"
     OkWebsocket.instance.Builder().setUrl(url).build().startSocket(object :
                WebsocketCallbackRule<String> {
                override suspend fun onMessageSuccess(massage: String) {
                    // 处理成功
                }

                override suspend fun onSocketDrop(err: String) {
                    // 处理失败
                }

                override suspend fun onClosed() {
                    // 关闭socket后再做的处理
                }

            })
```

### 3、发送给websocket 服务端信息：
```kotlin
    // 这里已经自行处理成json对象传递给后端，此处可以发任意信息
    OkWebsocket.instance.sendMsg(any)
    // ---------------------------------------------
    // 例如：
    OkWebsocket.instance.sendMsg(hashMapOf("event" to "message"))
```
