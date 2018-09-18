# 登录账户

## 

### Request schema

```
POST /user/login
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `username` | 用户昵称       | `string`     | admin                | `Yes` |
| `password `     | 密码          | `string`  | admin          | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300100` | 用户不存在或密码不正确          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "authorization": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiIsImp0aSI6ImxhYi1qd3QifQ.eyJpc3MiOiJodHRwOlwvXC9keHh5Y3kuYmp0dS5lZHUuY24iLCJhdWQiOiJodHRwOlwvXC9keHh5Y3kuYmp0dS5lZHUuY25cL2FkbWluIiwianRpIjoibGFiLWp3dCIsImlhdCI6MTUzNTcwNDU1NywiZXhwIjoxNTYxNjI0NTU3LCJwYXlsb2FkIjp7InVzZXJuYW1lIjoiYmVpamlhbyIsInR5cGUiOjAsInByb2plY3RzIjpbeyJpZCI6MSwibmFtZSI6Ilx1OGJmZVx1OTg5OFx1NGUwMCIsImNyZWF0ZVRpbWVTdGFtcCI6MCwib3BlcmF0b3IiOiJhZG1pbiIsInN0YXR1cyI6MSwiY2xhc3NpZmljYXRpb24iOlt7ImlkIjoxLCJuYW1lIjoiXHU3ODE0XHU3YTc2XHU2MmE1XHU1NDRhIiwicHJvamVjdElkIjoxLCJjcmVhdGVUaW1lU3RhbXAiOjAsIm9wZXJhdG9yIjoiYWRtaW4iLCJzdGF0dXMiOjF9XX1dfX0.AOk9djP5HbfCI2XX58xLGd_uAJGOwoh3NzLwKqubuMQ",
        "user": {
            "id": 3,
            "username": "beijiao",
            "createTimeStamp": 1535689530,
        }
    }
}
```
