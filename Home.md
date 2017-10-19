
用户模块
========

### 1. 登录
url: /user/login
request : studentId, password
method : POST
response:

success:

```
{
    status: 1,
    msg: '登录成功',
    data : {
        userId": 4,
        "studentId": "2015010622",
        "userName": "韦燕宇",
        "password": "",
        "email": "chinayeonon@gmail.com",
        "avatar": null,
        "question": "你是谁",
        "answer": "韦燕宇",
        "role": 1,
        "createTime": 1507094755000,
        "updateTime": 1507730868000,
        "banned": 1
    }
}
```

fail
```
{
    status: 0,
    msg: '不存在该学号或者密码错误'
}
```

### 注册
url: /user/register
request : user(各种信息)
method : POST
response: 

success:

```
{
    status: 1
    msg: "注册成功"
}
```

fail
```
{
    status: 0,
    msg: "注册失败"
}
```

### 检查邮箱或者学号（暂定）
url: /user/check_valid
request : str, type(email 或者 student_id)
method : POST
response:


success:

```
{
    status: 1
    msg: "校验成功"
}
```

fail
```
{
    status: 0,
    msg: "学号已存在"
}
```

### 获取用户信息(登录状态下)
url: /user/get_user_info
request : none
method : GET

response:


success:

```
{
    status: 1
    data : {
        userId": 4,
        "studentId": "2015010622",
        "userName": "韦燕宇",
        "password": "",
        "email": "chinayeonon@gmail.com",
        "avatar": null,
        "question": "你是谁",
        "answer": "韦燕宇",
        "role": 1,
        "createTime": 1507094755000,
        "updateTime": 1507730868000,
        "banned": 1
    }
}
```

fail
```
{
    status: 0,
    msg: "用户未登录"
}
```

### 重置密码获取密保问题（用户忘记密码情况下）
url: /user/forget_get_question
request : studentId
method : GET

response: 


success:

```
{
    status: 1
    data : "你是谁"
}
```

fail
```
{
    status: 0,
    msg: "该学号不存在"
}
```

或者

```
{
    status: 0,
    msg: "该用户没有填写密保问题"
}
```

### 检查密保问题的答案
url: /user/forget_check_answer
request : studentId, question, answer
method : POST

response: 


success:

```
{
    status: 1
    data : "83bb28f7-d53d-4e13-8bba-0795431ddb54" (这是一个token)
}
```

fail
```
{
    status: 0,
    msg: "问题答案错误"
}
```

### 重置密码
url: /user/forget_reset_password
request : studentId， newPassword， token
method : POST

response:


success:

```
{
    status: 1
    msg: "修改密码成功，请使用密码重新登录"
}
```

fail
```
{
    status: 0,
    msg: "该用户没有申请重置密码"
}
```

或者
```
{
    status: 0,
    msg: "token已经过期"
}
```

### 更新用户信息
url: /user/update_info
request : user(包括各种信息)
method : POST

response:


success:

```
{
    status: 1
    msg: "更新成功"
}
```

fail
```
{
    status: 0,
    msg: "更新失败"
}
```

### 获取用户信息（用户未登录，并强制登录）
url: /user/force_get_info
request : none
method : POST

response:


success:

```
{
    status: 1
    data : {
        "userId": 4,
        "studentId": "2015010622",
        "userName": "韦燕宇",
        "password": "",
        "email": "chinayeonon@gmail.com",
        "avatar": null,
        "question": "你是谁",
        "answer": "韦燕宇",
        "role": 1,
        "createTime": 1507094755000,
        "updateTime": 1507730868000,
        "banned": 1
    
    }
}
```

fail
```
{
    status: 10,
    msg: "未登录，强制登录status=10"
}
```

或者
```
{
    status : 0,
    msg: "该用户不存在"
}
```

### 重置密码（登录状态下）
url: /user/reset_password
request : oldPassword, newPassword
method : POST

response:


success:

```
{
    status: 1
    msg : "修改密码成功，请重新登录"
}
```

fail
```
{
    status: 0,
    msg: "原密码错误，请重新输入"
}
```

或者
```
{
    status : 0,
    msg: "该用户不存在"
}
```

### 登出（登录状态下）
url: /user/logout
request : user(包括各种信息)
method : POST

response:


success:

```
{
    status: 1
    msg : "登出成功"
}
```

fail
```
{
    status: 0,
    msg: "服务器异常"
}
```
