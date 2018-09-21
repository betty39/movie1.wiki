# 推荐的电影

## 

### Request schema

```
POST 
```
### Header Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| authorization             | 验证信息           | String       | ---               | Yes   |

### Body Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `401` | 验证token不通过          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "movies": [
            {
                "id": 26171,
                "userid": 5,
                "rating": 5.49335643822723,
                "movie": {
                    "movieid": 2342,
                    "moviename": "Hard Core Logo",
                    "averating": 3.6,
                    "director": "Bruce McDonald",
                    "showyear": "1996-10-25",
                    "picture": "http://image.tmdb.org/t/p/w185/xh9pDoIMztITSSaXz3Gnkcwz8NR.jpg",
                    "numrating": 270,
                    "nation": null,
                    "leadactors": "Hugh Dillon,Callum Keith Rennie,Julian Richings",
                    "screenwriter": null,
                    "description": "Bruce Macdonald follows punk bank Hard Core Logo on a harrowing last-gasp reunion tour throughout Western Canada. As magnetic lead-singer Joe Dick holds the whole magilla together through sheer force of will, all the tensions and pitfalls of life on the road come bubbling to the surface.",
                    "typelist": "Drama,Comedy,Music",
                    "backpost": "http://image.tmdb.org/t/p/w780/uuBSWCslVIVSxhkXctLfUqN8roA.jpg"
                },
                "movieId": 2342
            },
            {
                "id": 26173,
                "userid": 5,
                "rating": 5.1980122695795,
                "movie": {
                    "movieid": 3866,
                    "moviename": "Sunset Strip",
                    "averating": 2.8,
                    "director": "Adam Collis",
                    "showyear": "2000-08-18",
                    "picture": "http://image.tmdb.org/t/p/w185/ncThyoxoMl9XEoFgwJnJqburkfT.jpg",
                    "numrating": 36,
                    "nation": null,
                    "leadactors": "Anna Friel,Nick Stahl,Rory Cochrane,Adam Goldberg,Tommy Flanagan,John Randolph,Stephanie Romanov,Jared Leto,Mary Lynn Rajskub,Maurice Chasse,Krista Allen,Matthew Frauman,Justin Ashforth,Justin Ashforth,Brian Gattas,Judy Greer",
                    "screenwriter": null,
                    "description": "A day in Hollywood, 1972, with young people looking for the 24 hours that will change their lives. Zach will open that night for a British rocker at Whisky a Go-Go; he lives in a canyon and plays impromptu duets with a mysterious guitarist he doesn't see. Tammy is a costume designer, open to quick sex with the various rockers she works with and loved from afar by Michael, a photographer recovering from a case of the clap. His good friend is Felix, a morose, alcoholic songwriter. On hand for comic relief is Marty Shapiro, a fast-talking record producer. Getting ready for the gig at the club, Zach's performance, and the early-morning aftermath comprise the film.",
                    "typelist": "",
                    "backpost": "http://image.tmdb.org/t/p/w780"
                },
                "movieId": 3866
            },
            {
                "id": 26175,
                "userid": 5,
                "rating": 4.90480823457063,
                "movie": {
                    "movieid": 3822,
                    "moviename": "The Girl on the Bridge",
                    "averating": 3.8,
                    "director": "Patrice Leconte",
                    "showyear": "1999-03-31",
                    "picture": "http://image.tmdb.org/t/p/w185/ld5VGPwRsAvi6Gsv2tS0RCBQgZT.jpg",
                    "numrating": 676,
                    "nation": null,
                    "leadactors": "Vanessa Paradis,Daniel Auteuil,Demetre Georgalas,Catherine Lascault,Frédéric Pfluger,Isabelle Petit-Jacques,Mireille Mossé,Didier Lemoine,Bertie Cortez,Stéphane Metzger,Claude Aufaure,Farouk Bermouga,Nicolas Donato,Enzo Etokyo",
                    "screenwriter": null,
                    "description": "It's night on a Paris bridge. A girl leans over Seine River with tears in her eyes and a violent yearning to drown her sorrows. Out of nowhere someone takes an interest in her. He is Gabor, a knife thrower who needs a human target for his show. The girl, Adele, has never been lucky and nowhere else to go. So she follows him. They travel along the northern bank of the Mediterranean to perform.",
                    "typelist": "Drama,Comedy,Romance",
                    "backpost": "http://image.tmdb.org/t/p/w780/rZmeujCA8oo47PCsfuhMhGeVjm0.jpg"
                },
                "movieId": 3822
            }
        ]
    },
    "message": "ok"
}
```
