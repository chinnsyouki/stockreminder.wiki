# 如何用heroku创建免费提醒服务

<a name="eG7ut"></a>
### 使用场景
很多时候需要定时执行一些重复性且没什么技术含量的任务，比如：<br />

- 定时提醒我该交社保，该还信用卡了。
- 定时查看某只股票的价格。
- 定时给员工发送通知邮件。


<br />对于这种量小且个性化的需求，个人开发者可以选用heroku来作为免费云服务器，创建定时提醒服务。<br />

<a name="n3ZZU"></a>
### 事前准备

- Heroku账号注册：
   - 由于是国外的服务器，屏蔽了QQ邮箱，最好使用Gmail。
   - 准备一张信用卡（虽然是免费服务，但使用时依然需要绑定信用卡）。
- 绑定[WxPusher](https://wxpusher.zjiecode.com/docs/#/)：
   - 一款提供个性化微信提醒的服务。使用时需要提前关注并绑定其微信号。
   - 重点是免费，不过发送的消息里面会有广告。
- 安装[Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)：
   - 这是Heroku官方的命令行工具，通过Git来上传，管理代码。
   - 参考：[使用教程](https://ericjhang.github.io/archives/689940fd.html)



<a name="rPtEG"></a>
### 创建定时任务流程
<a name="bt8tp"></a>
#### 在Heroku上创建新app
登录进入Heroku Dashboard，创建创建一个新的app。<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/127593/1581240892209-8fd3c064-930a-48d2-bd64-90277e953dd8.png#align=left&display=inline&height=214&margin=%5Bobject%20Object%5D&name=image.png&originHeight=214&originWidth=1249&size=123227&status=done&style=none&width=1249)<br />
<br />填写自定义的项目名。要记住你填写的app-name，后续使用Git上传代码时会用到。<br />（服务器只能选择美国或欧洲，可能访问速度会比较慢）<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/127593/1581240927949-c91388ef-fc2f-4073-9ae0-ca530625ec55.png#align=left&display=inline&height=403&margin=%5Bobject%20Object%5D&name=image.png&originHeight=403&originWidth=713&size=20072&status=done&style=none&width=713)
<a name="u7Pc4"></a>
#### 添加插件Heroku Scheduler
进入新建的app，选择Resources选项卡。<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/127593/1581241372330-bdd05f9a-9f57-4c86-ba0b-f9b42058916b.png#align=left&display=inline&height=221&margin=%5Bobject%20Object%5D&name=image.png&originHeight=221&originWidth=1273&size=22337&status=done&style=none&width=1273)<br />Heroku Scheduler是一个官方提供的附加服务。可以定时执行自定义的job。<br />参考：[使用教程](http://lobster0429.logdown.com/posts/7800927)<br />

<a name="pg2QE"></a>
#### 上传Python脚本
比如你已经事前写好了一个发送邮件的Python脚本，将其命名为`sendEmail.py`，放在根目录下。<br />可以用以下命令将其上传到Heroku服务器上。<br />参考：[Heroku部署教程](https://medium.com/enjoy-life-enjoy-coding/heroku-%E6%90%AD%E9%85%8D-git-%E5%9C%A8-heroku-%E4%B8%8A%E9%83%A8%E7%BD%B2%E7%B6%B2%E7%AB%99%E7%9A%84%E6%89%8B%E6%8A%8A%E6%89%8B%E6%95%99%E5%AD%B8-bf4fd6f998b8)<br />

```powershell
heroku login  ##输入注册时的用户名和密码，登录Heroku。
heroku git:remote -a app-name  ##用Git远程连接Heroku仓库。
git push heroku master  ##用Git推送代码。
```

<br />**注意：**<br />在推送代码过程中，可能会需要验证你的`auth token`。可以使用以下命令查看：<br />

```powershell
heroku auth:token
```

<br />参考：[解决方案](https://stackoverflow.com/questions/27810419/git-push-heroku-master-is-still-asking-for-authentication/28331676)<br />

<a name="s3Rxd"></a>
#### 创建定时任务
选择要重复执行的时间，注意默认时区为UTC，要将其转换成东八区的北京时间再设定。<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/127593/1581242784912-b70198ac-ae3b-4505-87d8-8a4baf301b1a.png#align=left&display=inline&height=536&margin=%5Bobject%20Object%5D&name=image.png&originHeight=536&originWidth=403&size=32768&status=done&style=none&width=403)<br />
<br />填入下面要执行的命令，保存即可。<br />

```powershell
python sendEmail.py
```


<a name="tpXoV"></a>
#### 查看执行log
最后，可以用以下命令行来检查你的代码是否正常运行。<br />

```powershell
heroku logs --tail --app app-name
```
