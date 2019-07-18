**Test请求，即完全不处理response 以及完全返回 err的请求**

请求写法：
```kotlin
   fun doTest(){
        Okkt.instance.TestBuilder().setUrl("http://www.baidu.com").testGet(object : TestCallbackRule{
            override suspend fun onResponse(response: TestCallbackRule.Response) {
                Log.w("response","${response.body.toString()}----${response.heads}")
            }

            override suspend fun onErr(err: String) {
            }

        })
   }


```