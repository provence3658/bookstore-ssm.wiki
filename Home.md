## 门户_用户接口
### 1. 登录
user/login.do POST

***

> request

`username, password`

> fail

`{
    "status": 1,
    "msg": "密码错误"
}`

> success

`{
    "status": 0,
    "data": {
        "id": 12,
        "username": "provence",
        "email": "xxx@163.com",
        "phone": "12345434456",
        "role": 0
    }
}`
