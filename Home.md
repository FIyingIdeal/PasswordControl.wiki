**Welcome to the PasswordControl wiki!**

Shiro登录使用ajax请求登录认证两种方式：
1. 使用SpringMVC进行登录操作`subject.login()`，即将登录请求的URL设置为`anon`，不使用Shiro进行拦截过滤：

2. 自定义`Filter`(继承自`FormAuthenticationFilter`)进行`ajax`请求拦截并进行处理，不经过SpringMVC:


坑点：

1.`<input/>`定义在`<form>`表单中，即使不用`<form>`表单提交而采用`ajax`进行提交的话，后端无法通过`request.getParameter()`方式获取到参数（但通过@RequestBody绑定到一个实体类是可以的）。所以建议如果使用`ajax`进行前后端交互的话就不建议使用`<form>`表单了。另外Spring提供了一个`@ModelAttribute`标签来绑定`<form>`表单的`POST`请求参数。