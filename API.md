# API

## 关于 token

所有需要用户登录信息的请求都要求带上 token ，token 可以出现在三个地方，都能被接受：

1. 在 url 后面，比如 GET /shop?token=ABCDEFG...
2. 在 POST 的 data 中，比如 POST /shop/1/order, { token: 'ABCDEFG', item_list: {...} }
3. 在 cookie 中

三个地方只要出现了任何一处都能被接受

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
    role:  用户身份，仅成功才有，'seller' 表示商家，'customer' 表示顾客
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
获取自己的信息
URL:
    GET /user?token=0123456789ABCDEF
返回值:
    code:      0 表示成功 否则为错误代码
    msg
    user:
      {
        id:        用户 ID
        name:      用户名
        role:      用户身份 'seller' 表示商家 'customer' 表示顾客，下同
        nickname:  用户昵称
        photo:     用户头像的 URL
        address:   用户地址
        phone:     用户电话
        balance:   用户余额
      }

获取他人的信息
URL:
    GET /user/<user id>
返回值:
    code
    msg
    user:
      {
        id:        用户 ID
        name:      用户名
        role:      用户身份
        nickname:  用户昵称
        photo:     用户头像的 URL
      }
```

### 注册新用户

```
URL:
    POST /user
参数:
    name:       用户名，必填
    password:   用户密码，必填
    ... 其他选填
返回值:
    code
    msg
    user
```

### 修改用户信息

```
URL:
    PUT /user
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

示例：

```
$.ajax({
    method: 'PUT',
    data: {
        token: '0123456789ABCDEF',
        ....
    },
    success: function () {}
});
```

## 商店 `/shop`

### 获取商店列表

```
URL:
    GET /shop
    无需登录
参数:
    page_start: 需要返回的最小 ID，默认为 0
    page_count: 一页中的商店数量，默认为 10
返回值:
    code
    msg
    shops
      [
        id:      商店 ID
        owner:   商店拥有着 ID（应该是一个商家）
        name:    商店名
        photo:   商店图片地址
        phone:   商店电话
        address: 商店地址
      ]
```

### 获取商店信息

```
URL:
    GET /shop/<shop id>
返回值:
    code
    msg
    shop，加上 desc
```

### 修改商店信息

```
URL:
    PUT /shop/<shop id>
参数:
    token
    除了 id 之外都可以修改，类似修改用户信息，需要修改啥就传啥
返回值:
    code: 0 表示成功，否则为错误代码
    msg:  错误信息，仅错误才有
    若成功则返回新的商店信息 
```

### 删除商店

```
URL:
    DELETE /shop/<shop id>
参数:
    token
    需要保证操作者是商店主人
返回值:
    code
    msg
```

### 新建商店

```
URL:
    POST /shop
参数:
    token
    除了 id, owner 之外都可以提供，其中 name 为必须
返回值:
    code
    msg
    若成功则返回新商店信息
```

## 商品 `/item`

### 单个商品的

```
URL:
    GET /item/<item id>
返回值:
    code
    msg
    item
      {
        id:     商品 ID
        owner:  商品所属商家 ID
        shop:   商品所属商店 ID
        name:   商品名
        desc:   商品描述
        price:  商品价格
        photo:  商品图片的 URL
      }
```

### 罗列商店内的商品

```
URL:
    GET /shop/<shop id>/items
参数:
    page_start
    page_count
返回值:
    code
    msg
    items
      [
        商品信息，除了 desc
      ]
```

### 新增商品

```
URL:
    POST /shop/<shop id>/item
返回值:
    code
    msg
    item
```

### 修改商品

```
URL:
    PUT /item/<item id>
参数返回值如上面修改商店和用户信息的，但是要带上 token
```

### 删除商品

```
URL:
    DELETE /item/<item id>
```

## 订单信息 '/order'

### 新建订单

```
URL:
    POST /shop/<shop_id>/order
参数:
    token
    item_list: JSON.stringify({
        [item.id]: [item.numbers]
    })
返回:
    code
    order: {
        id,
        shop: 与上面的 shop 信息相同
        item_list: 这里是一个数组（而非提交的时候是一个对象）
            [
                {
                    item: 是上面的 item 信息
                    number: 该商品的数量
                }
            ]
        total,
        state: 0 表示已取消, 1 表示未付款, 2 表示用户已付款但商家未确认, 3 表示商家已确认, 4 表示已送达
        secret: 6 位数字，用于确认收货
    }
    msg
```

### 获取订单信息

```
URL:
    GET /order/<order_id>?token
返回:
    code
    order
    msg
NOTE:
    只能获取自己为该订单顾客的订单
```

### 获取订单列表

```
URL:
    GET /order?token
返回:
    code
    orders
    msg
NOTE:
    如果当前用户是 customer，则会获取到他下的订单，如果当前用户是 seller，则会获取到他的所有商店收到的订单
```

### 取消 / 付款 / 确认 订单

```
URL:
    POST /order/<order_id>/ (cancel / pay / confirm)
参数:
    token
返回:
    code
    order: 改变状态之后的订单
    msg
```

### 送达订单

```
URL:
    POST /order/<order_id>/deliver
参数:
    token
    secret: 顾客提供的订单 secret ，与订单中的 secret 相符合，才能送达成功
返回:
    code
    order
    msg
```

## 搜索

```
URL:
    GET /search?q=<keywords>
    空格用 + 号代替
返回:
    {
      shop: [ 商店信息 ]
      item: [ 商品信息 ]
    }
```
