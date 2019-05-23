```js
{
  entities: {
    tracks: {
      1: {
        id: 1,
        authorId: 11,
        url: "http://bucket.s3.amazonaws.com/paranoidandroid.mp3",
        imgUrl: "http://bucket.s3.amazonaws.com/paranoidandroid.jpg",
        title: "paranoid android",
        description: "90s classic"
        commentIds: [14,31,35]
      },
      2: {
        id: 2,
        authorId: 4,
        url: "http://bucket.s3.amazonaws.com/readeatsleep.mp3",
        imgUrl: "http://bucket.s3.amazonaws.com/readeatsleep.jpg",
        title: "read, eat, sleep",
        description: "experimental"
        commentIds: [4,21,32,41]
      },
    },
    users: {
      11: {
        id: 11,
        name: "person_man",
        email: "amaperson@aol.com"
        commentIds: [1, 3],     
        trackIds: [11, 32, 41],     
        likedIds: [3, 21, 31, 45],    
        followingIds: [1, 24, 28],    
        followerIds: [4]
      },
      24: {
        id: 24,
        name: "dudette",
        email: "xxsubtledetailsxx@hotmail.com"
        commentIds: [4, 6, 36, 62],     
        trackIds: [3, 15, 22],     
        likedIds: [4, 45, 55],    
        followingIds: [1, 3, 14, 15, 16, 18, 21],    
        followerIds: [4,6,7,11,26]
      },
    },
    comments: {
        14: {
            authorId: 14,
            trackId: 24,
            trackTime: 1:04:31,
            text: 'this is the cool part',
        },
    },
    trackLikes: {
      10: {
        likerId: 11,
        trackId: 1,
      },
      11: {
        likerId: 25,
        trackId: 1,
      },
      12: {
        likerId: 25,
        trackId: 3,
      },
    },
    follows: {
        4: {
            followerId: 21,
            followedId: 5,
        },
        11: {
            followerId: 6,
            followedId: 35,
        },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    trackForm: ["Track title cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```