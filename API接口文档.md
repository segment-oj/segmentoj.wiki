**自2020年6月12日起，此Wiki停止维护，SegmentOJ全面转向Restful API，未来此页面可能会被删除。**


# API接口文档

目前不全，并且部分API没有开发，建议先阅读API接口访问方式。

## application类

### user相关

#### 登陆

地址：`/api/application/user/login`

方式：POST

请求参数表：

```js
{
    "username": "xxx", // 用户名
    "password": "xxx" // 密码
}
```

返回值：20（成功）或41（失败）

**可能需要验证码**

#### 登出

地址：`/api/application/user/logout`

方式：POST

请求参数表：无

返回值：20（成功）42（未登录）

#### 注册

地址：`/api/application/user/register`

方式：POST

请求参数表：

```js
{
    "username": "xxx", /* 用户名 */
    "password": "xxx", /* 密码 */
    "email": "xxx" // 邮箱(必须发送但可以为空)
}
```

返回值：成功：20 失败：11 15

**需要验证码**

#### 修改用户信息

地址：`/api/application/user/change-settings`

方式：POST

请求参数表：

```js
{
    "username": "xxxx", //可选，不选则不修改这一项
    "newpassword": "xxxx", //可选，不选则不修改这一项
    "email": "xxxxx", //可选，不选则不修改这一项
    "home": "xxx", //主页内容 可选，不选则不修改这一项
    "password": "xxx" //当前密码，必须，否则报44错误
}
```

返回值：成功：20

### Problem相关

#### 题目列表

地址：`/api/application/problem/list`

方式：POST

请求参数表：无

返回值：成功：21

```js
{
    "code": 20,
    "msg": "Success",
    "res": [
        {
            "title": "A+B",
            "pid": 1001,
            "ptype": "P"
            "tags": [1, 2, 6] // 是标签编号
        }, 
        {
            "title": "Hello World",
            "pid": 1002,
            "ptype": "P",
            "tags": [1]
        },
        // --skip--
    ]
}
```

#### 按条件搜索题目

地址：`/api/application/problem/search`

方式：POST

请求参数表：相关搜索选项

```js
{
    "tags": [1, 2], // 按标签搜索
    "ptype": "BZOJ", // 按来源搜索
    "title": "Helloworld", // 按标题搜索
}
```

返回值：成功：21，格式与上一个相同

#### 提交代码

地址：`/api/application/problem/submit`

方式：POST

请求参数表：相关搜索选项

```js
{
    "pid": 1001,
    "ptype": "P",
    "lang": "cpp11", //语言，可以使用default
    "code-conetnt": "xxx" // 代码内容的base64编码
}
```

返回值：成功：20

**可能需要验证码**

