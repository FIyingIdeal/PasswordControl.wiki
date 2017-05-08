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

application/x-www-form-urlencoded是常见的表单发包方式，普通的表单提交或js发包默认都是通过这种方式。这种方式提交的窗体数据会被编码问k-v对，对于GET请求，浏览器会把form数据转换成一个字符串（name1=value1&name2=value2...），然后将这个字符串append到url后边用?分隔。
对于POST请求，也可以使用application/x-www-form-urlencoded方式发送数据，