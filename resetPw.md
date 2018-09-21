# 重置密码

## 

### Request schema

```
POST /user/resetPw
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `password `     | 重置后的密码          | `string`  | admin          | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `401` | 验证token不通过          |
| `300103` | 当前用户不存在，请重新登录          |

### Sample response

```json
{
    "code": 0,
    "data": true,
}
```
