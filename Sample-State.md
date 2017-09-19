#### Refactored errors reducer to just have 'session' errors slice rather than login AND sign up
```javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Jon Snow",
        username: "john_snow",
        img_url: "https://cdn.pixabay.com/photo/2016/10/21/14/46/norway-1758183_1280.jpg"
      }
      2: {
        id: 2,
        name: "Jaime Lannister",
        username: "jaime_lannister",
        img_url: "https://cdn.pixabay.com/photo/2016/03/29/21/04/peace-1289363_1280.png"
      },
      3: {
        id: 3,
        name: "Daenerys Targaryen",
        username: "daenerys_targaryen",
        img_url: "https://cdn.pixabay.com/photo/2017/01/13/07/57/dragon-1976596_1280.jpg"
      }
    },
    post: {
      1: {
        id: 1,
        body: "Wasted away again in Margaritaville",
        artist: "Jimmy Buffett",
        song: "Margaritaville",
        author_id: 1,
        likes: 92,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "It's only half-past twelve but I don't care, It's five o'clock somewhere",
        author_id: 3,
        artist: "Jimmy Buffett",
        song: "It's 5 O'Clock Somewhere",
        likes: 26,
        current_user_likes: true
      },
      3: {
        id: 3,
        body: "The ocean is my only medication, Wishing my condition isn't ever going to go away",
        author_id: 2,
        artist: "Zac Brown Band",
        song: "Knee Deep",
        likes: 7,
        current_user_likes: false
      },
      4: {
        id: 4,
        body: "Baby, I know you ain't scared to catch feels, Feels with me",
        author_id: 1,
        artist: "Calvin Harris",
        song: "Feels",
        likes: 84,
        current_user_likes: true
      }
    },
    songs: { // Because these are the only four songs contained in the current posts
      1: {
        id: 1,
        title: "Margaritaville",
        lyrics: "All song lyrics",
        img_url: "https://images.rapgenius.com/a27e972616804200a838bd01a9b2687d.443x289x1.png",
        artist_id: 1,
        album_id: 1
      },
      2: {
        id: 2,
        title: "It's 5 O'Clock Somewhere",
        lyrics: "All song lyrics",
        img_url: "https://images.genius.com/60de47412b4bb5e565244d5f8a43e539.237x174x1.jpg",
        artist_id: 1,
        album_id: 2
      },
      3: {
        id: 3,
        title: "Knee Deep",
        lyrics: "All song lyrics",
        img_url: "https://images.genius.com/bfbe473858099e3199aeae07c896395e.300x300x1.jpg",
        artist_id: 3,
        album_id: 3
      },
      4: {
        id: 4,
        title: "Feels",
        lyrics: "All song lyrics",
        img_url: "https://images.genius.com/a5116145dae7371f8239919f1cbe8a14.1000x1000x1.jpg",
        artist_id: 2,
        album_id: 4
      }
  },
  artists: { // Because these are the only three artists contained in the current posts
    1: {
      id: 1,
      name: "Jimmy Buffett",
      img_url: "https://t2.genius.com/unsafe/568x568/https%3A%2F%2Fimages.genius.com%2F60de47412b4bb5e565244d5f8a43e539.237x174x1.jpg",
    },
    2: {
      id: 2,
      artist: "Calvin Harris",
      img_url: "https://t2.genius.com/unsafe/568x568/https%3A%2F%2Fimages.genius.com%2F9169c2ee9a3014b921be2188c30700a7.1000x1000x1.jpg"
    },
    3: {
      id: 3,
      artist: "Zac Brown Band",
      img_url: "https://t2.genius.com/unsafe/396x396/https%3A%2F%2Fimages.genius.com%2Fc2d9e2b23c109c8823efe9385aac8494.1000x655x1.jpg"
    },
  albums: { // Because these are the only four albums contained in the current posts
    1: {
      id: 1,
      title: "Changes in Latitudes, Changes in Attitudes",
      img_url: "https://images.genius.com/6ff259d80834e64156785d38cca7296a.500x500x1.jpg",
      artist_id: 1,
    },
    2: {
      id: 2,
      title: "It's 5 O'Clock Somewhere (Single)",
      img_url: "https://images.genius.com/60de47412b4bb5e565244d5f8a43e539.237x174x1.jpg",
      artist_id: 1,
    },
    3: {
      id: 3,
      title: "You Get What You Give",
      img_url: "https://images.genius.com/db1938f1c8e9d3be36bc1688d2a05432.600x600x1.jpg",
      artist_id: 3,
    },
    4: {
      id: 4,
      title: "Funk Wav Bounces Vol. 1",
      img_url: "https://images.genius.com/a52c1743dc9e89eff57b84e327a62880.1000x1000x1.jpg",
      artist_id: 2,
    },
  ui: {
    loading: true/false
  },
  errors: {
    logIn: ["Incorrect username/password combination"],
    signIn: ["Password must be at least 6 characters",
             "Please enter a valid email", "Email is already taken",
             "Username is already taken"],
    postCreator: ["Post can't be blank, highlight the snippet you'd like to post"],
  },
  session: {
    currentUser: {
      id: 57,
      name: "Jon Snow",
      username: "jon_snow",
      img_url: "https://cdn.pixabay.com/photo/2016/10/21/14/46/norway-1758183_1280.jpg"
    }
  }
}



```