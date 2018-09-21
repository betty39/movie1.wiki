# 相似电影

## 

### Request schema

```
POST /movie/getsimilar
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `itemid` | 电影id       | `int`     | 1                | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "similars": [
            {
                "itemid1": 1,
                "itemid2": 1265,
                "similar": 0.630292800807313,
                "movie": {
                    "movieid": 1265,
                    "moviename": "Groundhog Day",
                    "averating": 3.9,
                    "director": "Harold Ramis",
                    "showyear": "1993-02-11",
                    "picture": "http://image.tmdb.org/t/p/w185/vXjVd0Vu0MXRZnga7wEnHIIhO5B.jpg",
                    "numrating": 39983,
                    "nation": null,
                    "leadactors": "Bill Murray,Andie MacDowell,Chris Elliott,Stephen Tobolowsky,Brian Doyle-Murray,Angela Paton,Rick Ducommun,Rick Overton,Robin Duke,Willie Garson,Ken Hudson Campbell,Michael Shannon,Harold Ramis,Marita Geraghty,Les Podewell,Tom Milanovich,Peggy Roeder,David Pasquesi,Lee R. Sellars,C.O. Erickson,Sandy Maschmeyer,Hynden Walch,Barbara Ann Grimes,Lucina Paquet,Brenda Pickleman,Eric Saiet,Rob Riley,Tony DeGuide,Robert Minkoff,Reni Santoni",
                    "screenwriter": null,
                    "description": "A narcissistic TV weatherman, along with his attractive-but-distant producer and mawkish cameraman, is sent to report on Groundhog Day in the small town of Punxsutawney, where he finds himself repeating the same day over and over.",
                    "typelist": "Romance,Fantasy,Drama,Comedy",
                    "backpost": "http://image.tmdb.org/t/p/w780/8mX6FV59T2dSeln4Vc3KLM133aZ.jpg"
                }
            },
            {
                "itemid1": 1,
                "itemid2": 3114,
                "similar": 0.615079585548259,
                "movie": {
                    "movieid": 3114,
                    "moviename": "Toy Story 2",
                    "averating": 3.8,
                    "director": "John Lasseter",
                    "showyear": "1999-10-30",
                    "picture": "http://image.tmdb.org/t/p/w185/3CmK3XurcLeUyMifCR28ibzupbB.jpg",
                    "numrating": 29265,
                    "nation": null,
                    "leadactors": "Tom Hanks,Tim Allen,Joan Cusack,Kelsey Grammer,Don Rickles,Jim Varney,Wallace Shawn,John Ratzenberger,Annie Potts,Wayne Knight,John Morris,Laurie Metcalf,Estelle Harris,R. Lee Ermey,Jodi Benson,Jonathan Harris,Joe Ranft,Andrew Stanton,Jeff Pidgeon,Corey Burton,John Lasseter,Mickie McGowan,Phil Proctor,Lee Unkrich,Sherry Lynn",
                    "screenwriter": null,
                    "description": "Andy heads off to Cowboy Camp, leaving his toys to their own devices. Things shift into high gear when an obsessive toy collector named Al McWhiggen, owner of Al's Toy Barn kidnaps Woody. Andy's toys mount a daring rescue mission, Buzz Lightyear meets his match and Woody has to decide where he and his heart truly belong.",
                    "typelist": "Animation,Comedy,Family",
                    "backpost": "http://image.tmdb.org/t/p/w780/9Kjxr4VCU0Y4DAuXkzR2moAy7DK.jpg"
                }
            },
            {
                "itemid1": 1,
                "itemid2": 588,
                "similar": 0.61129949056037,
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
                "itemid1": 1,
                "itemid2": 34,
                "similar": 0.579954343873984,
                "movie": {
                    "movieid": 34,
                    "moviename": "Babe",
                    "averating": 3.6,
                    "director": "Chris Noonan",
                    "showyear": "1995-07-18",
                    "picture": "http://image.tmdb.org/t/p/w185/gN6X3fwPya8pLffk9OEWV3DqBnE.jpg",
                    "numrating": 35633,
                    "nation": null,
                    "leadactors": "Christine Cavanaugh,Miriam Margolyes,Danny Mann,Hugo Weaving,Miriam Flynn,James Cromwell,Russi Taylor,Evelyn Krape,Michael Edward-Stevens,Charles Bartlett,Paul Livingston,Roscoe Lee Browne,Magda Szubanski,Zoe Burton,Paul Goddard,Wade Hayward,Brittany Byrnes,Mary Acres",
                    "screenwriter": null,
                    "description": "Babe is a little pig who doesn't quite know his place in the world. With a bunch of odd friends, like Ferdinand the duck who thinks he is a rooster and Fly the dog he calls mom, Babe realizes that he has the makings to become the greatest sheep pig of all time, and Farmer Hogget knows it. With the help of the sheep dogs Babe learns that a pig can be anything that he wants to be.",
                    "typelist": "Fantasy,Drama,Comedy,Family",
                    "backpost": "http://image.tmdb.org/t/p/w780/67jzzA7YqDTR5qIUhAH32cvkf53.jpg"
                }
            },
            {
                "itemid1": 1,
                "itemid2": 356,
                "similar": 0.575256860712927,
                "movie": {
                    "movieid": 356,
                    "moviename": "Forrest Gump",
                    "averating": 4.1,
                    "director": "Robert Zemeckis",
                    "showyear": "1994-07-06",
                    "picture": "http://image.tmdb.org/t/p/w185/yE5d3BUhE8hCnkMUJOo1QDoOGNz.jpg",
                    "numrating": 95051,
                    "nation": null,
                    "leadactors": "Tom Hanks,Robin Wright,Gary Sinise,Mykelti Williamson,Sally Field,Michael Conner Humphreys,Hanna Hall,Haley Joel Osment,Siobhan Fallon,Afemo Omilami,Peter Dobson,Sonny Shroyer,George Kelly,Sam Anderson,Margo Moorer,Christopher Jones,Kevin Mangan,Brett Rice,Daniel C. Striepeke,David Brisbin,Kirk Ward,Marlena Smalls,Kitty K. Green,Mark Matheisen,Al Harrington,Jed Gillin,Don Fischer,Matt Wallace,Mike Jolly,Michael Kemmerling,John Voldstad,Daniel J. Gillooly,Michael Burgess,Steven Griffith,Michael McFall,Michael McFall,Byron Minns,Stephen Bridgewater,John William Galt,Isabel Rose,Richard D'Alessandro,Michael Jace,Geoffrey Blake,Vanessa Roth,Dick Cavett,Tiffany Salerno,Tiffany Salerno,Joe Alaskey,Lazarus Jackson,Lazarus Jackson,Nora Dunfee,Hallie D'Amore,Michael Mattison,Charles Boswell,Timothy McNeil,Bob Penny,Greg Brown,Troy Christian,Bryan Hanna,Zach Hanner,Aaron Michael Lacey,Jacqueline Lovell,Brendan Shanahan,William Shipman,Robb Skyler,Mary Ellen Trainor",
                    "screenwriter": null,
                    "description": "A man with a low IQ has accomplished great things in his life and been present during significant historic events - in each case, far exceeding what anyone imagined he could do. Yet, despite all the things he has attained, his one true love eludes him. 'Forrest Gump' is the story of a man who rose above his challenges, and who proved that determination, courage, and love are more important than ability.",
                    "typelist": "Comedy,Drama,Romance",
                    "backpost": "http://image.tmdb.org/t/p/w780/4fT3pmeO7NnyT1TBkSElIDhVThU.jpg"
                }
            },
            {
                "itemid1": 1,
                "itemid2": 2355,
                "similar": 0.574777979918335,
                "movie": {
                    "movieid": 2355,
                    "moviename": "A Bug's Life",
                    "averating": 3.6,
                    "director": "John Lasseter",
                    "showyear": "1998-11-25",
                    "picture": "http://image.tmdb.org/t/p/w185/u9qGMRwcPwP0WETxulS5hKUsEum.jpg",
                    "numrating": 25125,
                    "nation": null,
                    "leadactors": "Dave Foley,Kevin Spacey,Julia Louis-Dreyfus,Hayden Panettiere,Phyllis Diller,Richard Kind,David Hyde Pierce,Joe Ranft,Denis Leary,Jonathan Harris,Madeline Kahn,Bonnie Hunt,Michael McShane,John Ratzenberger,Brad Garrett,Roddy McDowall,Edie McClurg,Alex Rocco,David Ossman,Sherry Lynn",
                    "screenwriter": null,
                    "description": "On behalf of \"oppressed bugs everywhere,\" an inventive ant named Flik hires a troupe of warrior bugs to defend his bustling colony from a horde of freeloading grasshoppers led by the evil-minded Hopper.",
                    "typelist": "Adventure,Animation,Comedy,Family",
                    "backpost": "http://image.tmdb.org/t/p/w780/gOvW00ZMoEiyRwXVkHPfBictPAl.jpg"
                }
            },
            {
                "itemid1": 1,
                "itemid2": 1270,
                "similar": 0.574642316450182,
                "movie": {
                    "movieid": 1270,
                    "moviename": "Back to the Future",
                    "averating": 3.9,
                    "director": "Robert Zemeckis",
                    "showyear": "1985-07-03",
                    "picture": "http://image.tmdb.org/t/p/w185/pTpxQB1N0waaSc3OSn0e9oc8kx9.jpg",
                    "numrating": 56430,
                    "nation": null,
                    "leadactors": "Michael J. Fox,Christopher Lloyd,Lea Thompson,Crispin Glover,Thomas F. Wilson,Claudia Wells,Marc McClure,Wendie Jo Sperber,George DiCenzo,Frances Lee McCain,James Tolkan,Harry Waters, Jr.,Billy Zane,J.J. Cohen,Casey Siemaszko,Donald Fullilove,Lisa Freeman,Cristen Kauffman,Elsa Raven,Will Hare,Ivy Bethune,Jason Marin,Katherine Britton,Jason Hervey,Maia Brewton,Courtney Gains,Richard L. Duran,Jeff O'Haco,Johnny Green,Jamie Abbott,Norman Alden,Read Morgan,Sachi Parker,Robert Krantz,Gary Riley,Karen Petrasek,George Buck Flower,Tommy Thomas,Granville 'Danny' Young,David Harold Brown,Lloyd L. Tolbert,Paul Hanson,Lee Brownfield,Robert DeLapp,Walter Scott,Charles L. Campbell,Deborah Harmon,Janine King,Huey Lewis,Tom Tangen,Arthur Tovey",
                    "screenwriter": null,
                    "description": "Eighties teenager Marty McFly is accidentally sent back in time to 1955, inadvertently disrupting his parents' first meeting and attracting his mother's romantic interest. Marty must repair the damage to history by rekindling his parents' romance and - with the help of his eccentric inventor friend Doc Brown - return to 1985.",
                    "typelist": "Adventure,Comedy,Science Fiction,Family",
                    "backpost": "http://image.tmdb.org/t/p/w780/x4N74cycZvKu5k3KDERJay4ajR3.jpg"
                }
            }
        ]
    },
    "message": "ok"
}
```
