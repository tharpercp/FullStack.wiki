```js

{
  entities: {
    photos: {
      1: {
        id: 1,
        imgLink: `www.pictr.com/cat/1.jpg`, 
        body: "Check out this cool cat!",
        userId: 11,
        tagIds: [1, 3, 6, 7],
      },
      2: {
        id: 2,
        imgLink: `www.pictr.com/dog/1.jpg`,
        body: "My new dog fido",
        userId: 25,
        tagIds: [4, 5, 6],
      },
      3: {
        id: 3,
        imgLink: `www.pictr.com/sunset/1.jpg`,
        body: "What a beautiful sunset",
        userId: 11,
        tagIds: [1],
      }
    },
    users: {
      11: {
        id: 11,
        username: "tyler1@gmail.com",       
      },
      25: {
        id: 25,
        username: "alex@hotmail.com",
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
             photoId: 1, 
             body: "Your cat looks so cute!",
             userId: 2,
          }
          2: {
             id: 2,
             photoId: 2,
             body: "What a gorgeous photo!",
             userId: 5,
          }
    },
    tags: {
       1: {
           id: 1,
           name: "cat",
           userId: 1,
           photoIds: [1, 2, 3]
          }
    },
  errors: {
    login: ["Incorrect username/password combination"],
    postPhotoForm: ["Photos must have a comment body"],
  },
  session: { currentUserId: 25 }
}