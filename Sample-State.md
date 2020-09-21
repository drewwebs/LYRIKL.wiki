```
{
  entities: {
    artist: {
      1: {
        id: 1,
        name: "The Beatles",
        description: "The Beatles were an English rock band formed in Liverpool in 1960."
        userId: null
      },
      2: {
        id: 2,
        name: "Cardi B",
        description: "Cardi B is an American rapper, songwriter, television personality, and actress."
        userId: 362
      },
    },
    albums: {
      1: {
        id: 1,
        title: "London Calling"
        description: "London Calling is the third studio album by English rock band the Clash."
        year: 1979
        artistId: 54
        songs: [674, 675, 676, 678, 679, 680, 681, 682, 683, 684, 685, 686]
      },
    },
    songs: {
      281: {
        id: 281,
        title: "Crank Dat"
        description: "Crank Dat was the first rap song to hit 2,000,000 downloads online."
        primaryTag: "Rap"
        albumId: 54
      },
      543: {
        id: 543,
        title: "exile"
        description: "'exile' describes two ex-lovers seeing each other following a break-up"
        primaryTag: "Pop"
        albumId: null
      },
    },
    users: {
      13: {
        id: 13,
        username: "genius_surveillance",
        email: "admin@genius.com"
        songsTranscribed: []
        annotations: [] 
        comments: [2, 3, 4, 6, 7, 8, 10, 11, 12, 13]       
      },
      88: {
        id: 88,
        username: "definitely_not_jcole",
        email: "coleworld@gmail.com
        songsTranscribed: [5, 13, 88]
        annotations: [1] 
        comments: [5, 9, 42, 99, 104, 151, 313]
      }
    annotations: {
      328091: {
        id: 328091,
        body: "There’s an interesting parallel to Swift’s August 2019 track 'Lover'",
        authorId: 88
        songId: 543      
      },
    },
    comments: {
      947: {
        id: 947,
        body: "Could also be a reference to 'Begin Again'",
        authorId: 90210
        songId: 543
      },
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment cannot be blank"],
    annotateForm: ["Annotation cannot be blank"]
    songForm: ["Artist cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```