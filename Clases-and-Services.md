## Classes

### Movie
- id: int
- title: String
- backdrop: String
- poster: String

### User
- username: String
- image: String
- favoriteList: Movie [ ]
- addFavorite (movie: Movie)

### Genre:
- id: int
- name: String

## Services

### Genres:
- genres: Genre[ ]
- genresListed: Genre[ ]

**Methods**
- updateGenres: void [ ] ( )
- getGenres: Genre[ ] ( )
- getRandomGenre: Genre ( )

### Movies:
- getNewest: Movie[5] ( )
- getByGenre: Movie[ ] (page: int, idGenre: int)

FindMovie: 
- find: Movie[ ] (query: String)
