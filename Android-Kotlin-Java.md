`Создание HTTP клиента`  

    import okhttp3.OkHttpClient
    
    object Client 
    {
	    private val loggingInterceptor = HttpLoggingInterceptor().apply
	    {
		    level = HttpLoggingInterceptor.Level.BODY()
	    }
	    private val okHttpClient = OkHttpClient.Builder()
		    .addInterceptor(loggingInterceptor)
		    .connectTimeout(timeout = 30, unit = java.util.concurrent.TimeUnit.SECONDS)
		    .readTimeout(timeout = 30, unit = java.util.concurrent.TimeUnit.SECONDS)
		    .build()
    }