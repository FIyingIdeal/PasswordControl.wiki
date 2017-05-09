随着RESTful的流行，越来越多的项目使用前后端分离的方式来进行开发和部署，但这种方式存在一个问题--跨域！有关跨域的信息请参考：
[Cross-Origin Resource Sharing](http://fengchj.com/?p=1888)
其中提到的两种跨域请求做下摘录：
1. 简单跨域请求
    当HTTP请求出现以下两种情况时，浏览器认为是简单跨域请求：

    1). 请求方法是GET、HEAD或者POST，并且当请求方法是POST时，Content-Type必须是application/x-www-form-urlencoded, multipart/form-data或着text/plain中的一个值；
    2). 请求中没有自定义HTTP头部。

    对于简单跨域请求，浏览器要做的就是在HTTP请求中添加Origin Header，将JavaScript脚本所在域填充进去，向其他域的服务器请求资源。服务器端收到一个简单跨域请求后，根据资源权限配置，在响应头中添加Access-Control-Allow-Origin Header。浏览器收到响应后，查看Access-Control-Allow-Origin Header，如果当前域已经得到授权，则将结果返回给JavaScript。否则浏览器忽略此次响应。

2. 带预检(Preflighted)的跨域请求。
    当HTTP请求出现以下两种情况时，浏览器认为是带预检(Preflighted)的跨域请求：

    1). 除GET、HEAD和POST(only with application/x-www-form-urlencoded, multipart/form-data, text/plain Content-Type)以外的其他HTTP方法。
    2). 请求中出现自定义HTTP头部。

    带预检(Preflighted)的跨域请求需要浏览器在发送真实HTTP请求之前先发送一个OPTIONS的预检请求，检测服务器端是否支持真实请求进行跨域资源访问，真实请求的信息在OPTIONS请求中通过Access-Control-Request-Method Header和Access-Control-Request-Headers Header描述，此外与简单跨域请求一样，浏览器也会添加Origin Header。服务器端接到预检请求后，根据资源权限配置，在响应头中放入Access-Control-Allow-Origin Header、Access-Control-Allow-Methods和Access-Control-Allow-Headers Header，分别表示允许跨域资源请求的域、请求方法和请求头。此外，服务器端还可以加入Access-Control-Max-Age Header，允许浏览器在指定时间内，无需再发送预检请求进行协商，直接用本次协商结果即可。浏览器根据OPTIONS请求返回的结果来决定是否继续发送真实的请求进行跨域资源访问。这个过程对真实请求的调用者来说是透明的。

通过上边链接文章的描述可知，解决跨域问题其实就是在请求头中添加相关的请求头信息，但需要明确的一点的是添加请求头信息是在服务器完成的，而不能手动控制你自己的请求头信息，如果这样做的话会发现浏览器报异常~ 以下开始讲述具体的解决方案：

如果你的应用使用的是Spring MVC 4.2+版本的话，可以使用Spring MVC提供的CORS解决跨域请求的问题，当然对于非Spring或4.2-版本的话也可以通过Filter的方式解决跨域请求问题的。

1. 使用Filter解决跨域请求问题
Filter是任意Servlet的前置过滤器，因此只需在Filter中设置Response的Header，然后将该Filter配置在web.xml中即可，与url-pattern匹配上的每次请求都会执行该Filter从而解决跨域问题。
XML配置方式：
```java
public class SimpleCORSFilter implements Filter {

    private static int count = 1;

    @Override
    public void init(FilterConfig filterConfig) throws ServletException {

    }

    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
                         FilterChain chain) throws IOException, ServletException {

        HttpServletResponse resp = (HttpServletResponse)response;

        resp.setHeader("Access-Control-Allow-Origin", "*");

        resp.setHeader("Access-Control-Allow-Methods", "POST, GET, OPTIONS, DELETE, PUT");

//	resp.setHeader("Access-Control-Max-Age", "3600");

        resp.setHeader("Access-Control-Allow-Headers", "Origin, x-requested-with, Content-Type, Accept");

        chain.doFilter(request, response);

        System.out.println("filter访问次数: "+count++);
    }

    @Override
    public void destroy() {

    }

}
```
```xml
<filter>
    <filter-name>corsFilter</filter-name>
    <filter-class>com.flyingideal.utility.SimpleCORSFilter</filter-class>
</filter>

<filter-mapping>
    <filter-name>corsFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```
