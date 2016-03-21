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

### 获取用户信息

```
URL:
    GET /user/info
返回值:
    id:        用户 ID
    name:      用户名
    nickname:  用户昵称
    photo:     用户头像的 URL
    address:   用户地址
    phone:     用户电话
    balance:   用户余额
```

### 修改用户信息

```
URL:
    POST /user/info
参数:
    token:     用户口令
    password:  用户密码
    nickname:  用户昵称
    address:   用户地址
    phone:     用户电话
    photo:     用户头像的文件（可以直接用 <input type="FILE" name="photo" /> 标签
    若不存在则可以不修改
返回值:
    code:      0 表示成功，否则为错误代码
    msg:       错误代码，只有失败才返回
    ...:       新的用户信息，参考上面一小节
```