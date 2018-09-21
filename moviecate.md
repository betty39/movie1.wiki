# 电影按分类列表

## 

### Request schema

```
POST /movie/movielist
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| categoryid             | 分类id           | int       | 1               | yes   |
| page             | 分页页数           | int       | 1               | yes   |
| size             | 条数           | int       | 20              | yes   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "movieList": [
            {
                "movcatid": 87778,
                "movieid": 588,
                "categoryid": 3,
                "movie": {
                    "movieid": 588,
                    "moviename": "Aladdin",
                    "averating": 3.7,
                    "director": "Ron Clements,John Musker",
                    "showyear": "1992-11-25",
                    "picture": "http://image.tmdb.org/t/p/w185/7f53XAE4nPiGe9XprpGAeWHuKPw.jpg",
                    "numrating": 51296,
                    "nation": null,
                    "leadactors": "Scott Weinger,Robin Williams,Linda Larkin,Jonathan Freeman,Frank Welker,Gilbert Gottfried,Douglas Seale,Charlie Adler,Corey Burton,Jim Cummings,Jack Angel,Philip L. Clarke,Jennifer Darling,Jerry Houser,Sherry Lynn,Mickie McGowan,Patrick Pinney,Phil Proctor,Debi Derryberry,Vera Lockwood,Bruce Adler,Brad Kane,Lea Salonga,Hal Smith",
                    "screenwriter": null,
                    "description": "Princess Jasmine grows tired of being forced to remain in the palace and she sneaks out into the marketplace  in disguise where she meets street-urchin Aladdin and the two fall in love, although she may only marry a prince. After being thrown in jail, Aladdin and becomes embroiled in a plot to find a mysterious lamp with which the evil Jafar hopes to rule the land.",
                    "typelist": "Animation,Family,Comedy,Adventure,Fantasy,Romance",
                    "backpost": "http://image.tmdb.org/t/p/w780/oZN5w508NSlrmcMql1wohhsQGIg.jpg"
                }
            },
            {
                "movcatid": 87768,
                "movieid": 595,
                "categoryid": 3,
                "movie": {
                    "movieid": 595,
                    "moviename": "Beauty and the Beast",
                    "averating": 3.7,
                    "director": "Gary Trousdale,Kirk Wise",
                    "showyear": "1991-11-13",
                    "picture": "http://image.tmdb.org/t/p/w185/b9QJr2oblOu1grgOMUZF1xkUJdh.jpg",
                    "numrating": 41937,
                    "nation": null,
                    "leadactors": "Paige O'Hara,Robby Benson,Richard White,Jerry Orbach,David Ogden Stiers,Angela Lansbury,Rex Everhart,Jesse Corti,Bradley Pierce,Hal Smith,Jo Anne Worley,Mary Kay Bergman,Kath Soucie,Alvin Epstein,Tony Jay,Brian Cummings,Alec Murphy,Kimmy Robertson,Frank Welker,Alex Murphy,David Ogden Stiers,Sherry Lynn",
                    "screenwriter": null,
                    "description": "Follow the adventures of Belle, a bright young woman who finds herself in the castle of a prince who's been turned into a mysterious beast. With the help of the castle's enchanted staff, Belle soon learns the most important lesson of all -- that true beauty comes from within.",
                    "typelist": "Romance,Family,Animation,Fantasy,Music",
                    "backpost": "http://image.tmdb.org/t/p/w780/r1xLXJ05bG8hV02No3xNhi8ZcK5.jpg"
                }
            },
            {
                "movcatid": 87762,
                "movieid": 594,
                "categoryid": 3,
                "movie": {
                    "movieid": 594,
                    "moviename": "Snow White and the Seven Dwarfs",
                    "averating": 3.6,
                    "director": "David Hand",
                    "showyear": "1937-12-20",
                    "picture": "http://image.tmdb.org/t/p/w185/bOtgcOIFBCUFdY2a737Na6gWQ0X.jpg",
                    "numrating": 20520,
                    "nation": null,
                    "leadactors": "Adriana Caselotti,Lucille La Verne,Harry Stockwell,Roy Atwell,Pinto Colvig,Otis Harlan,Scotty Mattraw,Billy Gilbert,Eddie Collins,Moroni Olsen,Stuart Buchanan,Marion Darlington,Purv Pullen",
                    "screenwriter": null,
                    "description": "A beautiful girl, Snow White, takes refuge in the forest in the house of seven dwarfs to hide from her stepmother, the wicked Queen. The Queen is jealous because she wants to be known as \"the fairest in the land,\" and Snow White's beauty surpasses her own.",
                    "typelist": "Fantasy,Animation,Family",
                    "backpost": "http://image.tmdb.org/t/p/w780/c66otZnSdri67kR7ps92kRX849o.jpg"
                }
            },
            {
                "movcatid": 87740,
                "movieid": 616,
                "categoryid": 3,
                "movie": {
                    "movieid": 616,
                    "moviename": "The Aristocats",
                    "averating": 3.4,
                    "director": "Wolfgang Reitherman",
                    "showyear": "1970-12-23",
                    "picture": "http://image.tmdb.org/t/p/w185/pXHpNfsZXX50vCb7Z39coEJCIka.jpg",
                    "numrating": 9935,
                    "nation": null,
                    "leadactors": "Phil Harris,Sterling Holloway,Scatman Crothers,Eva Gabor,Paul Winchell,Lord Tim Hudson,Vito Scotti,Thurl Ravenscroft,Dean Clark,Liz English,Gary Dubin,Nancy Kulp,Pat Buttram,George Lindsey,Monica Evans",
                    "screenwriter": null,
                    "description": "When Madame Adelaide Bonfamille leaves her fortune to Duchess and her children -- Bonfamille's prize family of domesticated house cats -- the butler plots to steal the money and kidnaps the heirs, leaving them out on a country road. All seems lost until the wily Thomas O'Malley Cat and his jazz-playing alley cats come to the Aristocats's rescue.",
                    "typelist": "Animation,Comedy,Family,Adventure",
                    "backpost": "http://image.tmdb.org/t/p/w780/kahabFJD9Z7HeX2RWf3guF8PDEz.jpg"
                }
            },
            {
                "movcatid": 87718,
                "movieid": 610,
                "categoryid": 3,
                "movie": {
                    "movieid": 610,
                    "moviename": "Heavy Metal",
                    "averating": 3.4,
                    "director": "Gerald Potterton",
                    "showyear": "1981-08-07",
                    "picture": "http://image.tmdb.org/t/p/w185/aWDqK6EhzTRKE7WvZE737Fbeo9D.jpg",
                    "numrating": 8673,
                    "nation": null,
                    "leadactors": "Rodger Bumpass,Jackie Burroughs,Joe Flaherty,Harold Ramis,John Candy,Don Francks,Caroline Semple,Richard Romanus,Susan Roman,Harvey Atkin,Al Waxman,Marilyn Lightstone,Glenis Wootton Gross,Eugene Levy,John Vernon,George Touliatos,August Schellenberg,Vlasta Vrána,Alice Playten",
                    "screenwriter": null,
                    "description": "A glowing orb terrorizes a young girl with a collection of stories of dark fantasy, eroticism and horror.",
                    "typelist": "Animation,Science Fiction",
                    "backpost": "http://image.tmdb.org/t/p/w780/iOGODt9Z92SHVEyuEQiN8wYidmQ.jpg"
                }
            },
            {
                "movcatid": 87681,
                "movieid": 631,
                "categoryid": 3,
                "movie": {
                    "movieid": 631,
                    "moviename": "All Dogs Go to Heaven 2",
                    "averating": 2.8,
                    "director": "Larry Leker,Paul Sabella",
                    "showyear": "1996-03-29",
                    "picture": "http://image.tmdb.org/t/p/w185/4JClwkSL1L64bkExyuShmm8zHLR.jpg",
                    "numrating": 2629,
                    "nation": null,
                    "leadactors": "Ernest Borgnine,Bebe Neuwirth,Charlie Sheen,Hamilton Camp,Steve Mackall,Dan Castellaneta,Dom DeLuise,Tony Jay,Jim Cummings,Wallace Shawn,Sheena Easton,George Hearn,Adam Wylie,Kevin Michael Richardson,Pat Corley",
                    "screenwriter": null,
                    "description": "Charlie and Itchy return to Earth to find Gabriel's Horn, but along the way meet up with a young boy named David, who ran away from home.",
                    "typelist": "Romance,Animation,Family,Adventure,Fantasy",
                    "backpost": "http://image.tmdb.org/t/p/w780/rOn7Avuue15trxMmrJvJeHUNIsV.jpg"
                }
            },
            {
                "movcatid": 87643,
                "movieid": 661,
                "categoryid": 3,
                "movie": {
                    "movieid": 661,
                    "moviename": "James and the Giant Peach",
                    "averating": 3.3,
                    "director": "Henry Selick",
                    "showyear": "1996-04-12",
                    "picture": "http://image.tmdb.org/t/p/w185/fDfgO1jkPAIX9ZbXka9XcOfDWl3.jpg",
                    "numrating": 12675,
                    "nation": null,
                    "leadactors": "Miriam Margolyes,Joanna Lumley,Pete Postlethwaite,Susan Sarandon,Richard Dreyfuss,Jane Leeves,David Thewlis,J. Stephen Coyle,Steven Culp,Cirocco Dunlap,Michael Girardin,Tony Haney,Kathryn Howell,Simon Callow,Paul Terry,Mario Yedidia",
                    "screenwriter": null,
                    "description": "When the young orphan boy James spills a magic bag of crocodile tongues, he finds himself in possession of a giant peach that flies him away to strange lands.",
                    "typelist": "Music,Adventure,Animation,Family",
                    "backpost": "http://image.tmdb.org/t/p/w780/xxxls5ndPmeFh5rnNjY2zm0kSlK.jpg"
                }
            },
            {
                "movcatid": 87616,
                "movieid": 673,
                "categoryid": 3,
                "movie": {
                    "movieid": 673,
                    "moviename": "Space Jam",
                    "averating": 2.8,
                    "director": "Joe Pytka",
                    "showyear": "1996-11-15",
                    "picture": "http://image.tmdb.org/t/p/w185/bJhVLribUKCrKv1h1WFqv4QmRWM.jpg",
                    "numrating": 12742,
                    "nation": null,
                    "leadactors": "Michael Jordan,Wayne Knight,Billy West,Dee Bradley Baker,Theresa Randle,Danny DeVito,Brandon Hammond,Larry Bird,Bill Murray,Charles Barkley,Patrick Ewing,Tyrone Bogues,Larry Johnson,Shawn Bradley,Ahmad Rashad,Del Harris,Vlade Divac,Cedric Ceballos,Jim Rome,Paul Westphal,Danny Ainge,Alonzo Mourning,A.C. Green,Charles Oakley,Derek Harper,Jeff Malone,Anthony Miller,Sharone Wright,Dan Castellaneta",
                    "screenwriter": null,
                    "description": "In a desperate attempt to win a basketball match and earn their freedom, the Looney Tunes seek the aid of retired basketball champion, Michael Jordan.",
                    "typelist": "Animation,Comedy,Drama,Family,Fantasy",
                    "backpost": "http://image.tmdb.org/t/p/w780/kBTdPNTAzagAY6UiwY957KCDGuu.jpg"
                }
            },
            {
                "movcatid": 87548,
                "movieid": 709,
                "categoryid": 3,
                "movie": {
                    "movieid": 709,
                    "moviename": "Oliver & Company",
                    "averating": 3.3,
                    "director": "George Scribner",
                    "showyear": "1988-11-18",
                    "picture": "http://image.tmdb.org/t/p/w185/m54pXsIUy3IJoaGhk3RwKsZQPG8.jpg",
                    "numrating": 3110,
                    "nation": null,
                    "leadactors": "Joey Lawrence,Billy Joel,Cheech Marin,Richard Mulligan,Roscoe Lee Browne,Sheryl Lee Ralph,Dom DeLuise,Taurean Blacque,Carl Weintraub,Robert Loggia,Natalie Gregory,William Glover,Bette Midler,Deborah Gates,Charles Bartlett,Jonathan Brandis,Kal David,Marcia Del Mar,Victor DiMattia,Judi M. Durand,Greg Finley,Javier Grajeda",
                    "screenwriter": null,
                    "description": "This animated take on Oliver Twist re-imagines Oliver as an adorable orphaned kitten who struggles to survive in New York City and falls in with a band of canine criminals led by an evil human. First, Oliver meets Dodger, a carefree mutt with street savoir faire. But when Oliver meets wealthy Jenny on one of the gang's thieving missions, his life changes forever.",
                    "typelist": "Animation,Comedy,Family",
                    "backpost": "http://image.tmdb.org/t/p/w780/9kgZc7BRePE2AHqWgF1DBrggQ8J.jpg"
                }
            },
            {
                "movcatid": 87533,
                "movieid": 729,
                "categoryid": 3,
                "movie": {
                    "movieid": 729,
                    "moviename": "Institute Benjamenta, or This Dream People Call Human Life",
                    "averating": 3.4,
                    "director": "Stephen Quay,Timothy Quay",
                    "showyear": "1995-08-01",
                    "picture": "http://image.tmdb.org/t/p/w185/w2bdb5sEwWMNHN08KntkS06z4wA.jpg",
                    "numrating": 121,
                    "nation": null,
                    "leadactors": "Alice Krige,Mark Rylance,Gottfried John,Daniel Smith",
                    "screenwriter": null,
                    "description": "Jakob arrives at the Institute Benjamenta (run by brother and sister Johannes and Lisa Benjamenta) to learn to become a servant. With seven other men, he studies under Lisa: absurd lessons of movement, drawing circles, and servility. He asks for a better room. No other students arrive and none leave for employment. Johannes is unhappy, imperious, and detached from the school's operation. Lisa is beautiful, at first tightly controlled, then on the verge of breakdown. There's a whiff of incest. Jakob is drawn to Lisa, and perhaps she to him. As winter sets in, she becomes catatonic. Things get worse; Johannes notes that all this has happened since Jakob came. Is there any cause and effect?",
                    "typelist": "Animation,Drama",
                    "backpost": "http://image.tmdb.org/t/p/w780/sR7HM39LD2EiqlGNKCNdXmhQmIC.jpg"
                }
            }
        ]
    },
    "message": "ok"
}
```

