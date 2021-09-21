[Home](Home)
# Backend Routes
## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `GET /api/users`
- `POST /api/users`

### `session`
- `POST /api/session`
- `DELETE /api/session`

### `arts`
- `GET /api/arts` - returns all arts
- `GET /api/arts/:id` - returns art
- `POST /api/arts` - creates art
- `PATCH /api/arts/:id` - edits art
- `DELETE /api/arts/:id` - deletes art

### `abouts`
- `GET /api/users/:id/about` - returns an about
- `PATCH /api/users/:id/about` - edits about

### `comments`
- `GET /api/arts/:artId/comments` - returns list of comments
- `POST /api/arts/:artId/comments` - creates a comment
- `PATCH /api/arts/:artId/comments/:id` - edits a comment
- `DELETE /api/arts/:artId/comments/:id` - deletes a comment

### `follows`
- `GET /api/users/:userId/follows/` - returns list of users (following :userId)
- `POST /api/users/:userId/follows/` - creates a follow (current user follows :userId)
- `DELETE /api/follows` - delete a follow

## Stretch Goals

### `blogs`
- `GET /api/blogs` - returns all blogs
- `GET /api/blogs/:id` - returns blog
- `POST /api/blogs` - creates a blog
- `PATCH /api/blogs/:id` - edits a blog
- `DELETE /api/blogs/:id` - deletes a blog

### `items`
- `GET /api/marketplace` - returns all items
- `GET /api/marketplace/:id` - returns an item
- `POST /api/marketplace` - creates an item
- `PATCH /api/marketplace/:id` - edits an item
- `DELETE /api/marketplace/:id` - deletes an item

### `carts`
- `GET /api/marketplace/cart/:id` - returns a cart
- `POST /api/marketplace/cart` - creates a cart
- `PATCH /api/marketplace/cart/:id` edits a cart
- `DELETE /api/marketplace/cart/:id` deletes a cart

### `magazines`
- `GET /api/magazines` - returns all magazines
- `GET /api/magazines/:id` - returns a magazine
- `POST /api/magazines` - creats a magazine
- `PATCH /api/magazines/:id` - edits a magazine
- `DELETE /api/magazines/:id` - deletes a magazine
