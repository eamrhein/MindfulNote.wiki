# Frontend Routes
+ `Root`
  + `App`
    + ` Left Nav`
    + (main component)

The following routes, defined in `app` will render specific pages when the user is _not logged in_.
+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`

The following routes, defined in `App`, will render components to the right of the left nav when the user _is logged in_.
+ `/usernotes`
  + `noteIndex`
    + `noteItem`
+ `/userNotebooks`
  + `notebookIndex`
+ `/notes/new`
  + `newNoteForm`
+ `/noteBooks/new`
  + `newNotebookForm`
+ `/notebooks/:Id/`
  + `noteBook`
+ `/tags/`
  + `tagsIndex`
    + `tagItem`