# 初始化

### 1、最简单初始化
```kotlin

class BaseApplication:Application (){
    override fun onCreate() {
        super.onCreate()
        Okkt.instance.setBase("http://xxxx").initHttpClient()
    }
}

```
> 此处不可以忽略base，必须强制要求规范代码。

### 2、各种带功能的初始化
```kotlin
class BaseApplication:Application (){
    override fun onCreate() {
        super.onCreate()
        Okkt.instance
       .setBase("http://xxxx.com")
       .isLogShow(true)
       .setErr("xxxx")
       .setNetClientType(Okkt.HTTPS_TYPE)
       .setTimeOut(1000L)
       .isNeedCookie(false)
       .initHttpClient()
    }
}

```
|方法名|参数类型|默认值|方法描述|
|--|--|--|--|
|isLogShow|Boolean|false|是否显示Log|
|setErr|String|"网络链接失效，请检查网络连接"|请求错误的时候弹出的提示内容|
|setTimeOut|Long|5000L|请求超时时间|
|isNeedCookie|Boolean|false|是否需要操作cookie|

**单独描述：setNetClientType方法**
有三个不同值：
```kotlin
       /**
         * 获取http请求的OkHttpclient对象
         */
        const val HTTP_TYPE = "HTTP"
        /**
         * 获取https请求的OkHttpclient对象
         */
        const val HTTPS_TYPE = "HTTPS"

        /**
         * 获取自定义OkHttpclient对象
         */
        const val COMMOM_TYPE = "COMMOM_TYPE"

```
默认是仅支持 HTTP请求对象 ，可选支持 HTTPS的请求对象以及自定义 COMMOM 的请求对象，自定义的对象为一个白对象，需要调用```OkHttpClientBuilder.Builder类中的规范方法```来进行自定义调教okhttp。从而通过此来达到各类的请求适配。

# Get请求


