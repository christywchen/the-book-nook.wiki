## /user
Users can register for accounts and see a list of book clubs they've joined.
```
POST /api/users
GET /api/users
GET /api/users/:userId/book-clubs
```

## /book-clubs
Users can create and join book clubs. When users create book clubs, the api route leverages the chatroom table to create chatrooms for the book club. Users can also add and remove books from the reading lists of book clubs they belong to.

```
GET /api/book-clubs/
GET /api/book-clubs/:id
POST /api/book-clubs
PATCH /api/book-clubs/:id
DELETE /api/book-clubs/:id
```

```
GET /api/book-clubs/:id/books
POST /api/book-clubs/:id/books/:id
PATCH /api/book-clubs/:id/books/:id
DELETE /api/book-clubs/:id/books/:id
```

```
GET /api/book-clubs/:id/users
POST /api/book-clubs/:id/users/:id
DELETE /api/book-clubs/:id/users/:id
```

## /books
Users can get a list of all books in the database, create new books, and edit book records.

```
GET /api/books
GET /api/books/:id
POST /api/books
PATCH /api/books/:id
```