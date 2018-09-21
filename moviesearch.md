# 搜索电影

## 

### Request schema

```
POST /movie/serchbyname
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `moviename` | 搜索匹配的名字       | `string`     | the                | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "movies": [
            {
                "movieid": 71184,
                "moviename": "Valentino: The Last Emperor",
                "averating": 3.5,
                "director": "Matt Tyrnauer",
                "showyear": "2009-01-01",
                "picture": "http://image.tmdb.org/t/p/w185/2b6DEEJmJRleOL5JmBzclbT2Evu.jpg",
                "numrating": 44,
                "nation": null,
                "leadactors": "Valentino Garavani,Giancarlo Giammetti,Doutzen Kroes,Nati Abascal,Giorgio Armani,Jeannie Becker,Marisa Berenson,Matthew Broderick,Michael Caine,Joan Collins,Jacqueline de Ribes,Vicomtesse Jacqueline de Ribes,Alessandra Facchinetti,Dante Ferretti,Tom Ford,Anne Hathaway,Elizabeth Hurley,Karl Lagerfeld,Elle Macpherson,Donatella Versace,Diane von Fürstenberg,Alek Wek,Anna Wintour",
                "screenwriter": null,
                "description": "Film which travels inside the singular world of one of Italy's most famous fashion designers, Valentino Garavani, documenting the colourful and dramatic closing act of his celebrated career and capturing the end of an era in global fashion.  However, at the heart of the film is a love story - the unique relationship between Valentino and his business partner and companion of 50 years, Giancarlo Giammetti. Capturing intimate moments in the lives of two of Italy's richest and most famous men, the film lifts the curtain on the final act of a nearly 50-year reign at the top of the glamorous and fiercely competitive world of fashion. (Storyville)",
                "typelist": "Documentary",
                "backpost": "http://image.tmdb.org/t/p/w780/tCs6D37AGOWQw5qhQ66mGm9xhzg.jpg"
            },
            {
                "movieid": 1960,
                "moviename": "The Last Emperor",
                "averating": 3.8,
                "director": "Bernardo Bertolucci",
                "showyear": "1987-10-21",
                "picture": "http://image.tmdb.org/t/p/w185/gnKVWiegQ6IoaYA0miR0OdPyI5P.jpg",
                "numrating": 8203,
                "nation": null,
                "leadactors": "John Lone,Peter O'Toole,Joan Chen,Dennis Dun,Ryuichi Sakamoto,Ruocheng Ying,Victor Wong,Maggie Han,Ric Young,Cary-Hiroyuki Tagawa,Fumihiko Ikeda,Richard Vuu,Tsou Tijger,Tao Wu,Daxing Zhang,Vivian Wu,Lisa Lu,Hideo Takamatsu,Basil Pao,Henry O,Chen Kaige,Constantine Gregory,Shi Liang,Shu Chen,Cai Hongxiang,Glen Murphy,Biao Wang,Yu Li",
                "screenwriter": null,
                "description": "A dramatic history of Pu Yi, the last of the Emperors of China, from his lofty birth and brief reign in the Forbidden City, the object of worship by half a billion people; through his abdication, his decline and dissolute lifestyle; his exploitation by the invading Japanese, and finally to his obscure existence as just another peasant worker in the People's Republic.",
                "typelist": "Drama,History",
                "backpost": "http://image.tmdb.org/t/p/w780/36bUqxQYAsPTYCfVjrcxecGqMZr.jpg"
            }
        ]
    },
    "message": "ok"
}
```
