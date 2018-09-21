# 电影详情

## 

### Request schema

```
POST /movie/description
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `movieid` | 电影id       | `int`     | 1                | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `400100` | 电影不存在          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "reviewList": [
            {
                "star": 4.5,
                "reviewtime": "2018-08-19",
                "content": "hhhhh",
                "username": "betty1"
            },
            {
                "star": 5,
                "reviewtime": "2018-03-27",
                "content": "nice",
                "username": "betty"
            },
            {
                "star": 2,
                "reviewtime": "2018-09-21",
                "content": "the shawshank nice",
                "username": "betty"
            },
            {
                "star": 3,
                "reviewtime": "2018-09-21",
                "content": "嘿哈",
                "username": "betty"
            },
            {
                "star": 2,
                "reviewtime": "2018-09-21",
                "content": "wefas",
                "username": "betty"
            },
            {
                "star": 3,
                "reviewtime": "2018-09-21",
                "content": "sfa",
                "username": "betty"
            },
            {
                "star": 3,
                "reviewtime": "2018-09-21",
                "content": "sdfa",
                "username": "betty"
            },
            {
                "star": 4,
                "reviewtime": "2018-09-21",
                "content": "非常好",
                "username": "betty"
            },
            {
                "star": 3,
                "reviewtime": "2018-09-21",
                "content": "嘻嘻嘻嘻",
                "username": "betty"
            },
            {
                "star": 3,
                "reviewtime": "2018-09-21",
                "content": "lalalal",
                "username": "betty"
            },
            {
                "star": 4,
                "reviewtime": "2018-09-21",
                "content": "kkkk",
                "username": "betty"
            },
            {
                "star": 4,
                "reviewtime": "2018-09-21",
                "content": "sfassaaa",
                "username": "betty"
            },
            {
                "star": 0,
                "reviewtime": "2018-09-21",
                "content": "sdfas",
                "username": "betty"
            },
            {
                "star": 0,
                "reviewtime": "2018-09-21",
                "content": "ssfa",
                "username": "betty"
            },
            {
                "star": 0,
                "reviewtime": "2018-09-21",
                "content": "哈哈哈哈哈",
                "username": "betty"
            },
            {
                "star": 0,
                "reviewtime": "2018-09-21",
                "content": "故事很好，演技棒！",
                "username": "betty"
            }
        ],
        "moviedescription": [
            {
                "movieid": 318,
                "moviename": "The Shawshank Redemption",
                "averating": 4.4,
                "director": "Frank Darabont",
                "showyear": "1994-09-23",
                "picture": "http://image.tmdb.org/t/p/w185/9O7gLzmreU0nGkIB6K3BsJbzvNv.jpg",
                "numrating": 95100,
                "nation": null,
                "leadactors": "Tim Robbins,Morgan Freeman,Bob Gunton,Clancy Brown,Mark Rolston,James Whitmore,Gil Bellows,William Sadler,Jeffrey DeMunn,Larry Brandenburg,Neil Giuntoli,Brian Libby,David Proval,Joseph Ragno,Jude Ciccolella,Paul McCrane,Renee Blaine,Scott Mann,John Horton,Gordon Greene,Alfonso Freeman,V.J. Foster,Frank Medrano,Mack Miles,Gary Lee Davis,Ned Bellamy,Brian Delate,Don McManus,Dorothy Silver,Dion Anderson,Robert Haley,Bill Bolender,John R. Woodward,Rohn Thomas,Brian Brophy,Ken Magee,James Babson,Fred Culbertson,Alonzo F. Jones,Actor Sergio Kato,Neil Summers,Philip Ettington",
                "screenwriter": null,
                "description": "Framed in the 1940s for the double murder of his wife and her lover, upstanding banker Andy Dufresne begins a new life at the Shawshank prison, where he puts his accounting skills to work for an amoral warden. During his long stretch in prison, Dufresne comes to be admired by the other inmates -- including an older prisoner named Red -- for his integrity and unquenchable sense of hope.",
                "typelist": "Drama,Crime",
                "backpost": "http://image.tmdb.org/t/p/w780/xBKGJQsAIeweesB79KC89FpBrVr.jpg"
            }
        ]
    },
    "message": "ok"
}
```
