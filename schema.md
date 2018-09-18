# API Schema

## HOST

接口以 `HTTP` 协议进行通信

- 生产

```
http://localhost:8080
```

- 开发


## 请求方法

默认为 `POST` ，除非特别指定则使用其他请求方法如 `GET`

## 请求数据格式

默认采用 `Json Body` 的传参方式，请求 `Header` 设置为

```
Content-Type: application/json
```

以 `Javascript JQuery AJAX` 为例：

```javascript
var settings = {
    "async": true,
    "crossDomain": true,
    "url": "http://lunixy.api.dev.juzigo.com:1088/traffic/train/line?language=en-US",
    "method": "POST",
    "headers": {
        "content-type": "application/json",
        "cache-control": "no-cache",
    },
    "processData": false,
    "data": "{\n\t\"test\": 1\n}"
}

$.ajax(settings).done(function (response) {
    console.log(response);
});
```

## 请求响应

数据响应格式为

```json
{
    "code": 0,
    "data": {
        "key": "value"
        ...
    }
}
```

- 正常返回时 `code` 为 `0` ，异常情况在各个接口都有说明

- 返回的数据要遵循 `key-value` 的格式，如获取用户列表

```json
// 正确的格式
{
    "code": 0,
    "data": {
        "users": [
            { "name": "lunixy", "age": 27 },
            { "name": "lunixy", "age": 27 },
            { "name": "lunixy", "age": 27 }
        ]
    }
}

// 错误的格式
{
    "code": 0,
    "data": [
        { "name": "lunixy", "age": 27 },
        { "name": "lunixy", "age": 27 },
        { "name": "lunixy", "age": 27 }
    ]
}

后续补充
