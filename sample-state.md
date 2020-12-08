```{
  entities: {
    users: {
      101: {
        username: "xXx_CoolDude_xXx",
        email: "cooldudewastaken@zmail.com"
      }
    },
    stories: {
      100: {
        title: "The Stranger",
        userId: "Albert Camus",
        complete: true
      }
    },
    chapters: {
      20: {
        title: "Issac",
        userId: 12,
        storyId: 60,
        body: "Isaac and his mother lived alone in a small house on a hill. Isaac kept to himself, drawing pictures and playing with his toys as his mom watched Christian broadcasts on the television.
Life was simple, and they were both happy.",
        chapterNumber: 1,
        published: false
      }
    },
    comments: {
      150: {
        commenterId: 7,
        chapterId: 120,
        body: "I FELT THE SMAE WAY"
      },
      151: {
        commenterId: 7,
        chapterId: 120,
        parentCommentId: 150,
        body: "*same"
    },
    collections: {
      62: {
        title: "Classics",
        userId: 20
      },
      65: {
        title: "Stories which will never get finished",
        userId: 5
      }
    },
    storyCollections: {
      203: {
        collectionId: 62,
        storyId: 100
      }
    },
    votes: {
       4: {
         chapterId: 127,
         userId: 6
       }
    }
  },
  errors: {
    StoryForm: ["Title can't be empty'],
    login: ["User can't be found"]
  },
  session: {
    currentUserId: 999
  }
}