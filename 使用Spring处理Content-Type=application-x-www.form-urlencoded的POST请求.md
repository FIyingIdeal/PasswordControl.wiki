# Content-Type
HTTP请求头中的Content-Type属性用来指定请求和响应的HTTP内容类型，常见的Content-Type有：
1. text/html (默认)
2. text/plain
3. text/css
4. text/javascript
5. application/x-www-form-urlencoded
6. multipart/form-data
7. application/json
8. application/xml

application/x-www-form-urlencoded是常见的表单发包方式，普通的表单提交或js发包默认都是通过这种方式。这种方式提交的窗体数据会被编码为k-v对，对于GET请求，浏览器会把form数据转换成一个字符串（name1=value1&name2=value2...），然后将这个字符串append到url后边用?分隔。
对于POST请求，也可以使用application/x-www-form-urlencoded方式发送数据，提交的数据格式需要手动转化为与上述GET请求描述的形式（name1=value1&name2=value2...）一致，而不可以是一个json对象或JSON.stringify(Object)转换后的字符串。实际提交的请求格式如下（使用Fiddler获取的包信息）：
![POST请求格式](C:\Users\Administrator\Desktop\1.png)

这种方式提交的POST请求与平时遇到的POST请求不同，提交的信息并不在RequestBody中，而是类似GET请求是在URL中（表述不一定正确，在Spring获取参数时使用@RequestBody会报错，但使用@RequestParam没有问题），所以在Spring Controller中接收参数的时候有如下几种方式：

1. 使用@RequestParam接收参数（如果请求参数的名称与方法中名称一致的话可以省略@RequestParam）
```java
@PostMapping(value = "/loginValid")
public Map<String, Object> login(@RequestParam String username, @RequestParam String password) {...}
```

2. Controller中的方法接收一个Bean，但要保证Bean中的属性与请求参数的参数名保持一致：
```java
@PostMapping(value = "/loginValid")
public Map<String, Object> login(User user) {...}
```

在@PostMapping中还提供了一个`consumes`参数，用来指定该方法可处理的请求头中Content-Type的方式：
```java
@PosetMapping(value = "/loginValid", consumes = "x-www-form-urlencoded")
public Map<String, Object> login(String username, String password) {...}
```
这样的话，该方法将只处理Content-Type='x-www-form-urlencoded'的请求。