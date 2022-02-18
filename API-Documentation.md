## /user
Users can register for accounts and see a list of book clubs they've joined.
```
POST /api/users
GET /api/users
GET /api/users/:userId/book-clubs
```

## /book-clubs
Users can create and join book clubs. When users create book clubs, the api route leverages the chatroom table to create chatrooms for the book club.

```
GET /api/book-clubs/
GET /api/book-clubs/:id
POST /api/book-clubs
PATCH /api/book-clubs/:id
DELETE /api/book-clubs/:id
```

```
GET /api/book-clubs/:id/users
POST /api/book-clubs/:id/users/:id
DELETE /api/book-clubs/:id/users/:id
```

## /books
Users can create books and edit them. Users can add books to their book club's reading list and delete them.
```
GET /api/books
GET /api/books/:id
POST /api/books
POST /api/books/:id/book-club/:id
PATCH /api/books/:id
DELETE /api/books/:id/book-club/:id
```