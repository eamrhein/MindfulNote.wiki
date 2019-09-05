# Backend Routes
## HTML
* `GET` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET` `/api/users/:id` - Gets a user, their notebooks, and their notes.
* `POST` `/api/users` - Creates a new user.
### `session`
* `POST` `/api/session` - Logs in a user.
* `DELETE` `/api/session` - Logs out a user.
### `notebooks`
* `POST` `/api/notebooks` - Create a notebook.
* `PATCH` `/api/notebooks/:id` - Edit a notebook title.
* `DELETE` `/api/notebooks/:id` - Delete a notebook.
### `notes`
* `POST` `/api/notes` - Create a note.
* `PATCH` `/api/notes/:id` - Edit/update a note.
* `DELETE` `/api/notes/:id` - Delete a note.
### `tags`
* `POST` `/api/tags/` - create a tag.
* `DELETE` `/api/tags/:id` - Delete a note.
### `notetags`
* `POST` `/api/notetags/` - create a notetag.
* `DELETE` `/api/notetags/:id` - Delete a notetag.
