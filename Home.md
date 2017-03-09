### 一、文档说明 
使用原生的http协议有时候会发生几种不好判断处理的情况。比如用户不存在登陆失败或者权限不够的时候，返回前端时需要手动设置http状态码。但是在前端接收到后端发来的信息的时候，并不会知道这个返回的信息是框架里http协议自动生成的还是服务器发回来的。
为了解决这个问题，可以按照如下方式来进行定义：一般情况下会返回下面（返回值）的格式，此时http的状态码是200，但是在返回数据的格式中的code可能是其它的情况，比如登陆失败可能是400或者其它。

返回值:
```
{
  "code":200,//HTTP协议标准返回码
  "enmsg":"ok",//若不为ok，则说明出现问题，这里的返回值是保证不会改变的
  "cnmsg":"成功",//这里返回中文的信息，若非成功会返回错误信息
  "data":null//根据请求响应的数据
}
```
状态码`code`:
<table>
    <tr>
        <th>code</th>
        <th>描述</th>
    </tr>
    <tr>
        <td>200</td>
        <td>若enmsg为ok，则表示操作成功；若是失败，就会把错误信息cnmsg传给用户。</td>
    </tr>
    <tr>
        <td>302</td>
        <td>跳转，在App中一般不会返回。</td>
    </tr>
    <tr>
        <td>400</td>
        <td>上传数据格式错误或者其他的原因，具体看cnmsg中描述。</td>
    </tr>
    <tr>
        <td>401</td>
        <td>身份错误，需要重新登录。</td>
    </tr>
    <tr>
        <td>403</td>
        <td>用户权限不足或者用户试图访问不属于用户的资源，可将错误原因直接返回给用户。</td>
    </tr>
    <tr>
        <td>404</td>
        <td>请求地址不存在。</td>
    </tr>
    <tr>
        <td>500</td>
        <td>服务器内部错误，相应cnmsg信息会直接提示用户。</td>
    </tr>
</table>
### 二、接口目录
#### 1. [用户]( https://github.com/harryfyodor/Sanxing-BE/wiki/1.-user%E2%80%94%E7%94%A8%E6%88%B7)
具体接口有：<del>登录，注册，获取tags，选择个人tags</del>
#### 2. [问题]( https://github.com/harryfyodor/Sanxing-BE/wiki/2.-question%E2%80%94%E9%97%AE%E9%A2%98)
具体接口有：获取问题，回答问题，<del>问题好评</del>，广播问题，广播问题的回答，<del>回答好评</del>
#### 3. [个人]( https://github.com/harryfyodor/Sanxing-BE/wiki/3.-mine%E2%80%94%E4%B8%AA%E4%BA%BA)
具体接口有：查看历史，查看周报（词卡，量化数据，推荐文章，精选回答）
#### 4. [管理后台]( https://github.com/harryfyodor/Sanxing-BE/wiki/4.-manage%E2%80%94%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0)
具体接口有：发布广播问题，<del>添加/修改/删除问题，tags管理，对应tags添加文章</del>

### 三、技术细节
1. 数据库使用Mongodb，使用Mongoose，详细文档可以上官网查阅。
Mongodb就使用默认端口。
2. session缓存使用redis，在打开server之前要记得打开redis服务器。
Redis就使用默认端口。（主要用来存储session）
3. 使用babel转义，routes中使用async/await处理异步吧。
4. 在dev分支上进行开发，clone下来之后记得checkout，push或者pull都在dev分支上。
```
git clone git@....
git checkout -b dev
git pull origin dev
// 修改完，上传前先add，commit，pull再：
git push origin dev
```