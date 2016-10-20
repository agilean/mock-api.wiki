# 模拟jsonp的跨域请求

**`这个例子假设前端采用jquery来调用jsonp跨域请求，模拟获取用户列表api——/users，返回一系列user的json对象`**

##前端请求指定api的url以及callback函数名称为`callBackFunctionName`，具体代码如下：
<img src="https://github.com/agilean/mock-api/blob/master/wiki-content/ex-jsonp-client.png" width="450">

<br/>

##采用GET方法的请求，api为users，具体设置如下：：
<img src="https://github.com/agilean/mock-api/blob/master/wiki-content/ex-jsonp-req.png" width="450">

<br/>

##有些浏览器(比如chrome)会检查jsonp响应的mime type，所以返回的Content-type需要设置成`application/javascript`，返回结果中应该以一个与客户端一致的js函数名称`callBackFunctionName`开头，然后函数内包含真正要返回的json值；具体设置如下：：
<img src="https://github.com/agilean/mock-api/blob/master/wiki-content/ex-jsonp-resp.png" width="450">
