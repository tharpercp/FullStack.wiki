```js

{
  entities: {
    photos: {
      1: {
        id: 1,
        img_link: `www.pictr.com/cat/1.jpg`, 
        body: "Check out this cool cat!",
        authorId: 11,
      },
      2: {
        id: 2,
        img_link: `www.pictr.com/dog/1.jpg`,
        body: "My new dog fido",
        authorId: 25,
      },
      3: {
        id: 3,
        img_link: `www.pictr.com/sunset/1.jpg`,
        body: "What a beautiful sunset",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        email: "tyler1@gmail.com",       
      },
      25: {
        id: 25,
        email: "alex@hotmail.com",
      }
    },
    albums: {
        1: {
           id: 1, 
           userId: 2,
           body: "Check out my new cat album!"
        }
    },
    comments: {
          1: {
             id: 1,
             photo_id: 1, 
             body: "Your cat looks so cute!"
          }
          2: {
             id: 2,
             photo_id: 2,
             body: "What a gorgeous photo!"
          }
    },
    tags: {
       1: {
           id: 1,
           tag_name: "cat",
           user_id: 1,
           post_id: 1,
          }
    },
  errors: {
    login: ["Incorrect username/password combination"],
    postPhotoForm: ["Photos must have a comment body"],
  },
  session: { currentUserId: 25 }
}