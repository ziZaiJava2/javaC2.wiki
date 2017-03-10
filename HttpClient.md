Apache 的一个开源项目， 用来在代码里调用其它http服务。

# HttpClient 这个类是用来执行后面定义的HttpRequest。
* CloseableHttpClient
常规可以用HttpClients.createDefault() 来创建一个默认的httpClient。 或者调用HttpClients.custom() 来创建一个HttpClientBuilder 
然后调build提供的各种方法设置自己想要的httpClient。 然后调用builder.build()来创建 httpClient.

# HttpRequest 一般会用具体的实现类
* HttpGet
* HttpPost
* HttpDelete
* HttpPatch
* HttpPut

# HttpEntity 代表HttpRequest中的body数据。或者HttpResponse中返回的body数据。
* StringEntity
* FileEntity
* InputStreamEntity

# HttpResponse 当调用httpClient的execute()方法会返回执行结果 CloseableHttpResponse对象
* CloseableHttpResponse.getStatusLine() 返回StatusLine 对象， 可以调用StatusLine.getStatusCode()获取http返回码
* CloseableHttpResponse.getEntity() 来获取返回数据。

# 例子
```java
    public static UserDTO getUser() throws ClientProtocolException, IOException {
        CloseableHttpClient httpclient = HttpClients.createDefault();

        HttpGet hg = new HttpGet("http://localhost:8080/users/1");
        CloseableHttpResponse res = httpclient.execute(hg);
        HttpEntity he = res.getEntity();


        ObjectMapper mp = new ObjectMapper();
        UserDTO user = mp.readValue(he.getContent(), UserDTO.class);
        System.out.println("");
        return user;
    }
    
    public static void addUser() throws ClientProtocolException, IOException {
        CloseableHttpClient httpclient = HttpClients.createDefault();
        HttpPost hp = new HttpPost("http://localhost:8080/users");
        UserDTO user = new UserDTO();
        user.setUserName("wei");
        user.setGender("fm");
        ObjectMapper om = new ObjectMapper();
        String userJson = om.writeValueAsString(user);
        StringEntity st = new StringEntity(userJson, "utf-8");
        hp.setEntity(st);
        
        hp.setHeader("Content-Type", "application/json");
        CloseableHttpResponse res = httpclient.execute(hp);
        System.out.println("");
    }

```
