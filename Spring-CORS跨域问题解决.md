随着RESTful的流行，越来越多的项目使用前后端分离的方式来进行开发和部署，但这种方式存在一个问题--跨域！有关跨域的信息请参考：

[Cross-Origin Resource Sharing](http://fengchj.com/?p=1888)

[跨域资源共享 CORS 详解](http://www.ruanyifeng.com/blog/2016/04/cors.html)

其中提到的两种跨域请求做下摘录：

1. 简单跨域请求
    当HTTP请求出现以下两种情况时，浏览器认为是简单跨域请求：

    1). 请求方法是GET、HEAD或者POST，并且当请求方法是POST时，Content-Type必须是application/x-www-form-urlencoded, multipart/form-data或着text/plain中的一个值；

    2). 请求中没有自定义HTTP头部。

    对于简单跨域请求，浏览器要做的就是在HTTP请求中添加Origin Header，将JavaScript脚本所在域填充进去，向其他域的服务器请求资源。服务器端收到一个简单跨域请求后，根据资源权限配置，在响应头中添加Access-Control-Allow-Origin Header。浏览器收到响应后，查看Access-Control-Allow-Origin Header，如果当前域已经得到授权，则将结果返回给JavaScript。否则浏览器忽略此次响应。

2. 带预检(Preflighted)的跨域请求。
    当HTTP请求出现以下两种情况时，浏览器认为是带预检(Preflighted)的跨域请求：

    1). 除GET、HEAD和POST(only with application/x-www-form-urlencoded, multipart/form-data, text/plain Content-Type)以外的其他HTTP方法;

    2). 请求中出现自定义HTTP头部。

    带预检(Preflighted)的跨域请求需要浏览器在发送真实HTTP请求之前先发送一个OPTIONS的预检请求，检测服务器端是否支持真实请求进行跨域资源访问，真实请求的信息在OPTIONS请求中通过Access-Control-Request-Method Header和Access-Control-Request-Headers Header描述，此外与简单跨域请求一样，浏览器也会添加Origin Header。服务器端接到预检请求后，根据资源权限配置，在响应头中放入Access-Control-Allow-Origin Header、Access-Control-Allow-Methods和Access-Control-Allow-Headers Header，分别表示允许跨域资源请求的域、请求方法和请求头。此外，服务器端还可以加入Access-Control-Max-Age Header，允许浏览器在指定时间内，无需再发送预检请求进行协商，直接用本次协商结果即可。浏览器根据OPTIONS请求返回的结果来决定是否继续发送真实的请求进行跨域资源访问。这个过程对真实请求的调用者来说是透明的。

通过上边链接文章的描述可知，解决跨域问题其实就是在请求头中添加相关的请求头信息，但需要明确的一点的是添加请求头信息是在服务器完成的，而不能手动控制你自己的请求头信息，如果这样做的话会发现浏览器报异常~ 但有一点除外：设置cookie。默认情况下跨域请求是不允许携带cookie的，可以通过在ajax请求中带`withCredentials: true`并设置服务器端的`allowCredentials=true`就可以在浏览器和服务器之间传递cookie了。<font color=#FF0000>但如果要发送cookie，Access-Control-Allow-Origin就不能设置为'*'，必须执行明确的，与请求网页一致的域名</font>。同时，cookie依然遵循同源策略，只有用服务器域名设置的Cookie才会上传，其他域名的cookie并不会上传，且（跨源）原网页代码中的`document.cookie`也无法读取服务区域名下的cookie。

以下开始讲述具体的解决方案：

如果你的应用使用的是Spring MVC 4.2+版本的话，可以使用Spring MVC提供的CORS解决跨域请求的问题，当然对于非Spring或4.2-版本的话也可以通过Filter的方式或自定义HandlerInterceptor解决跨域请求问题的。

1. 使用Filter解决跨域请求问题

Filter是任意Servlet的前置过滤器，因此只需在Filter中设置Response的Header，然后将该Filter配置在web.xml中即可，与url-pattern匹配上的每次请求都会执行该Filter从而解决跨域问题。

* XML配置方式：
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
将该Filter配置到web.xml中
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

* Java Config方式配置(SpringBoot)
```java
@Configuration
public class WebConfig extends WebMvcConfigurerAdapter {

    @Bean
    public FilterRegistrationBean filterRegistrationBean() {
        // 对响应头进行CORS授权
        MyCorsRegistration corsRegistration = new MyCorsRegistration("/**");
        corsRegistration.allowedOrigins(CrossOrigin.DEFAULT_ORIGINS)
                .allowedMethods(HttpMethod.GET.name(), HttpMethod.HEAD.name(), HttpMethod.POST.name(), HttpMethod.PUT.name())
                .allowedHeaders(CrossOrigin.DEFAULT_ALLOWED_HEADERS)
                .exposedHeaders(HttpHeaders.SET_COOKIE)
                .allowCredentials(CrossOrigin.DEFAULT_ALLOW_CREDENTIALS)
                .maxAge(CrossOrigin.DEFAULT_MAX_AGE);

        // 注册CORS过滤器
        UrlBasedCorsConfigurationSource configurationSource = new UrlBasedCorsConfigurationSource();
        configurationSource.registerCorsConfiguration("/**", corsRegistration.getCorsConfiguration());
        CorsFilter corsFilter = new CorsFilter(configurationSource);
        return new FilterRegistrationBean(corsFilter);
    }
}
```
2. 自定义HandlerInterceptor解决跨域请求

HandlerInterceptor是Spring MVC提供的拦截器，与Filter相似，但只能作用于Spring MVC，即只对DispatcherServlet下的请求拦截有效，它是请求进入Handler的最后一道防线。
```java
public class CORSInterceptor extends HandlerInterceptorAdapter {

    private String origin  = "";

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        origin = request.getHeader("Origin");
        //设置允许携带身份信息，即cookie
        response.addHeader("Access-Control-Allow-Credentials", "true");
        //指定服务器端允许进行跨域资源访问的来源域，使用通配符*表示允许任何域的JavaScript资源访问
        //但是如果将Access-Control-Allow-Credentials设置为ture的话，Access-Control-Allow-Origin必须是一个明确的域，而不能使用通配符
        response.addHeader("Access-Control-Allow-Origin", origin);
        //指定服务器允许进行跨域资源访问的请求方法列表，一般用在响应预检请求上
        response.addHeader("Access-Control-Allow-Methods", "POST,GET,PUT,DELETE,OPTION");
        //指定服务器允许进行跨域资源访问的请求头列表，一般用在响应预检请求上
        response.addHeader("Access-Control-Allow-Headers", "X-Requested-With,Content-Type,Accept");

        return true;
    }
}
```
配置到spring配置文件中：
```xml
<mvc:interceptors>
     <mvc:interceptor>
         <mvc:mapping path="/**"/>
         <bean class="com.flyingideal.interceptor.CORSInterceptor"/>
     </mvc:interceptor>
</mvc:interceptors>
```

3. Spring CORS解决跨域请求问题（CorsInterceptor）

Spring CORS属于在拦截器阶段来解决跨域问题的（CorsInterceptor），与上边的方式类似，只不过由Spring为我们提供了实现，使用起来较为简便：

* XML配置方式
```xml
<mvc:cors>
    <mvc:mapping path="/api/**" 
                 allowed-origins="http://domain1.com, http://domain2.com" 
                 allowed-methods="GET, PUT" 
                 allowed-headers="header1, header2, header3" 
                 exposed-headers="header1, header2" 
                 allow-credentials="false" 
                 max-age="123" />
 
    <!-- 可以配置多个mvc:mapping -->
    <mvc:mapping path="/resources/**" allowed-origins="http://domain1.com" /> 
</mvc:cors>
```
最简单的配置只需要给定path即可，即
```xml
<mvc:cors>
    <mvc:mapping path="/api/**" /> 
</mvc:cors>
```

* Java Config配置方式
```java
@Configuration
//@EnableWebMvc
public class WebConfig extends WebMvcConfigurerAdapter { 
    @Override 
    public void addCorsMappings(CorsRegistry registry) { 
        registry.addMapping("/api/**") 
                .allowedOrigins("http://domain2.com") 
                .allowedMethods("PUT", "DELETE") 
                .allowedHeaders("header1", "header2", "header3") 
                .exposedHeaders("header1", "header2") 
                .allowCredentials(false)
                .maxAge(3600); 
    }
}
```
同样，最简配置只需要设置path:
```java
@Configuration
//@EnableWebMvc
public class WebConfig extends WebMvcConfigurerAdapter { 
    @Override 
    public void addCorsMappings(CorsRegistry registry) { 
        registry.addMapping("/api/**"); 
    }
}
```

Spring还提供了一个@CrossOrigin注解来解决跨域问题，其本质与CorsInterceptor一样，但使用更为方便。该注解用于Controller类或类中的方法，配合@RequestMapping使用，默认情况下，@CrossOrigin允许所有的origins和所有Http请求进行跨域，也可以设置响应的属性来进行个性化控制：
```
* value / origins : 设置允许的域，在源码中可以看到，这两个属性用@AliasFor注解设置了别名为对方，默认*，允许所有的域；
* allowedHeaders : 设置允许的Request Header，默认允许所有Request Header;
* exposedHeaders : 设置允许的Response Header，默认为空;
* methods : 设置允许的HttpMethod， 默认允许所有的请求;
* allowCredentials : 设置是否允许携带cookie，默认false不允许携带;
* maxAge : 设置maxAge，即该次验证的有效时间，该时间段内的所有请求默认都允许进行跨域， 默认30分钟；
```
使用方法如下：
```java
//允许请求路径为/login的所有请求进行跨域 
@CrossOrigin
@RequestMapping("/login")
public User login(User user) {...}
```

参考：

[Cross-Origin Resource Sharing](http://fengchj.com/?p=1888)

[spring-framework-reference/CORS](http://docs.spring.io/spring/docs/4.3.0.RC2/spring-framework-reference/htmlsingle/#cors)

[SpringMVC开启CORS支持](http://www.jianshu.com/p/d05303d34222)

[跨域资源共享（CORS）介绍及在Spring MVC with Shiro 的应用](http://piscesilent.github.io/post/CORS/)