# 欢迎来到 EVCode 的 Wiki！
该库旨在帮助其他项目集成邮箱验证码功能！

# 引入

首先，安装本库
```
pip install EVCode
```

这是一个最简实例：
``` Python
import EVCode

evc = EVCode.EVCode('smtp.office365.com','debug967login@outlook.com','<<填入密码>>')

print(evc.send_verification_code("debug967@outlook.com"))
```
这个程序实际上进行了如下工作：
1. 导入EVCode
2. 初始化EVCode类，提供的3个参数实际上是smtp服务器地址，发送邮件的邮箱地址以及其密码
3. 向 debug967@outlook.com 发送一份验证码邮件，并且把验证码打印到终端
