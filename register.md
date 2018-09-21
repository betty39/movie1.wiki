# 注册

## 

### Request schema

```
POST /user/register
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `username` | 用户昵称       | `string`     | admin                | `Yes` |
| `password `     | 密码          | `string`  | admin          | `Yes` |
| ` email`     | 邮箱          | `string`  | test@test.com          | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300101` | 该昵称已存在，请换一个          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "user": {
            "id": 3,
            "username": "beijiao",
            "createTimeStamp": 1535689530,
        }
    }
}
```
