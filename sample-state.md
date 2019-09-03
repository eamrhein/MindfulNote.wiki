```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "thisisatest@appacademy.io",
        authoredNoteIds: [1, 3, 5],
        createdNoteBookIds: [2, 7]
      }
    },
    notes: {
      11: {
        id: 11,
        title: "My awesome book",
        body: "It was the best of times...",
        authorId: 1,
        notebookID: 2,
        tag_ids: [22, 7, 13]
      }
    },
    notebooks: {
      10: {
        id: 1
        title: "My creative writing"
        author_id: 1,
        notebookNotes: [1, 2, 99]
      }
    },
    tags: {
      12: {
        id: 1
        tag_name: "Physics Homework"
        note_ids: [1,3,88]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    noteTitle: ["Note title can't be blank"],
    notebookTitle: ["Notebook title can't be blank"],
    noteBody:["Note body can't be blank"],
    notebookBody:["Notebook body can't be blank"],
    tagName:["Tag name cant be blank"],
  },
  session: { currentUserId: 25 }
}
```