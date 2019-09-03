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
        note_id: 1,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    noteTitle: ["Note Title can't be blank"],
    notebookTitle: ["Notebook Title can't be blank"],
    noteBody:["Note Body can't be blank"],
    notebookBody:["Notebook Body can't be blank"],
  },
  session: { currentUserId: 25 }
}
```