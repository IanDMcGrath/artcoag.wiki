[Home](Home)
```js
state: {
  entities: {
    users: {
      1: {id: 1, username: Samuntee, avatar: "http://pm1.narvii.com/6729/4171fe6a86d9b106361a21f369009cd29acb1849v2_00.jpg"}
    },
    abouts: { 
      1: {id: 1, owner_id: 1, world_location: "Austin, TX", job_description: "3D Generalist", looking_for_work: false, body: "hello, am sam"}
    },
    arts: {
      1: {id: 1, artist_id: 1, format: true, title: "blue squares in my eyes", description: "animated breakdown of the desert speed racer I posted last week", url: "https://uncrate.com/p/2017/07/zarooq-sandracer-1.jpg"}
    },
    comments: {
      1: {id: 1, commenter_id: 2, posted_id: 1, parent_id: null, body: "Really nice to see art breakdowns again"}
    },
    likes: {
      1: {id: 1, liker_id: 1, liked_id: 1}
    },
    follows: {
      1: {id: 1, follower_id: 2, followee_id: 1}
    },
    softwares: {
      1: {id: 1, name: "3DS Max", url: "https://www.autodesk.com/", icon_img_url: "https://www.pngfind.com/pngs/m/607-6078165_autodesk-3ds-max-3d-computer-graphics-computer-icons.png"},
      2: {id: 2, name: "ZBrush", url: "https://pixologic.com/", icon_img_url: "https://icons.iconarchive.com/icons/dakirby309/simply-styled/256/ZBrush-icon.png"},
      3: {id: 3, name: "Substance Designer", url: "https://www.substance3d.com/", icon_img_url: "https://cdn.iconscout.com/icon/free/png-64/adobe-substance-designer-2521751-2132643.png"}
    }
  },
  ui: {???},
  errors: {
    login: ["Invalid Username or Password"],
    artForm: ["Title cannot be blank"],
    commentForm: ["Body cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```