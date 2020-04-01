**`HTML`**
* `GET /staticPagesController#Root`

**`users`**
* `GET /api/users`
* `POST /api/users` - sign up

**`session`**
* `POST /api/session` - login
* `DELETE /api/session` - logout

**`nodes`**
* `GET /api/nodes` - return relevant nodes
* `GET /api/nodes/:id` - returns node
* `POST /api/nodes` - creates a node
* `PATCH /api/nodes` - edits a node
* `DELETE /api/nodes` - removes a node

**`tags`**
* `POST /api/nodes/:node_id/tags` - tag a node
* `DELETE /api/nodes/:node_id/tags` - untag a node