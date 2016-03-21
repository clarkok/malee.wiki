# API

## 用户 `/user`

### 登陆

```
URL:
    POST /user/login
参数:
    username: 用户名
    password: 登陆密码
返回值:
    code:  0 表示成功，否则表示错误代码
    token: 用户口令，仅成功才有
    msg:   错误信息，仅失败才有
```

示例：
```
$.post(
  '/user/login',
  {
    username: 'username',
    password: 'password'
  },
  function (data) {
    console.log(data);
  }
);

{
  code: 0,
  token: '0123456789ABCDEF'
}
```

### 登出

```
URL:
    POST /user/logout
参数:
    token: 用户口令
无论如何无返回值
```

示例：
```
$.post(
  '/user/logout',
  { token: '0123456789ABCDEF' }
);
```

