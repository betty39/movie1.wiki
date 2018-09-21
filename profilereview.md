# 发布评论

## 

### Request schema

```
POST /profile/review
```
### Header Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| authorization             | 验证信息           | String       | ---               | Yes   |

### Body Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `movieid` | 电影id       | `int`     | 1                | `Yes` |
| `content `     | 评价内容         | `string`  | nice          | `Yes` |
| `star `     | 评星         | `double`  | 5.0          | `Yes` |

### Error code
| 值       | 含义                         |
| ---      | ---                         |
| `401` | 用户验证错误          |

### Sample response

```json
{
    "code": 0,
    "data": {
            "status": true,
        }
    }
}
```
