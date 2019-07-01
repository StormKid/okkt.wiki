### 1、直接请求
  Okkt.instance.Builder().setUrl("/part").get(object:CallbackRule<String>{
            override suspend fun onSuccess(entity: String, flag: String) {
            }

            override suspend fun onFailed(error: String) {
            }

  })