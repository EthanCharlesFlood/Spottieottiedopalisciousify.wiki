 {
  entities: {
    Playlists: {
      1: {
        id: 1,
        title: "Workout Music",
        img_url: dummy_link.com
        song_ids: [1,2]
      },

     },
     songs: {
      1: {
        id: 1
        song_name: "dummy song"
        artist_name: "dummies"
        album_name: "dummy_album"
        song_file: "link/file"
     },
      2: {
        id: 2
        song_name: "the only other song in this brief playlist"
        artist_name: "other dummies"
        album_name: "dummmies two"
        song_file: link
      },
     },
   ui: {
    loading: true/false
   },
   current_song: {
      id: 1
      title: "name"
      duration: x ms
      song_file: link
      status: [playing, paused]
   },
   errors: {
    login: ["Incorrect username/password combination"],
   },
   session: { currentUserId: 1 }
 }