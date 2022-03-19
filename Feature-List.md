# Authentication: Account Login/Signup

* Users can sign up, log in, log out
* Unauthenticated users can see a list of books on the homepage
* Once authenticated, users can also see events that pertain to them as well as create events.

# Key Feature: Book Clubs

* **Book Club Creation**: A user can create a book club and add information about its name, capacity, and a short description.
  * When a user creates a book club, two chatrooms are automatically instantiated for that club: General Chat and Spoilers Chat. 

* **View Book Clubs**: Users can see a list of book clubs that they can join.
  * Users who join the book club are automatically added to the chatrooms and can start chatting in the room.

* **Update Book Clubs**: Book club creators can update information about their book club after creating it.

* **Delete Book Clubs**: Book club creators can delete their book club
  * When a book club is deleted, it will also remove book club members, book club chatrooms, chatroom messages, and book club books.

# Key Feature: Book Club Books

* **Book Club Book Creation**: A user can browse books in the database and add them to the reading list of any book club they are a part of. Book club book status is automatically set at _Upcoming_.

* **View Book Club Books**: Users can go to their dashboard and click on one of their book clubs to see which books have been added to their book club's reading list.

* **Edit Book Club Books**: Any member can update the status of a book on the book club's reading list. They can change book status between _Upcoming_, _Reading_, and _Read_.

* **Delete Books**: The book club creator or the member who suggested the book can remove a book from the book club's reading list.

# Additional Features:

* **Books**: Creation, Viewing, Updating
  * Users can add new books to the database, browse a list of books in the database, and edit book information.
* **Book Club Membership**: Creation, Viewing, Deleting
  * Users can join and leave book clubs.
* **Book Search**: Users can search for books based on title or author. 
  * Search bar displays query results as users input text as well as an option to see the results page.
* **Image Uploading**: Users can upload or replacem images for book clubs or books via AWS S3 bucket.
  * Users can see on the edit form the file name of the photo that is currently being used.

# Planned Features:
* **Book Voting**: Creation, Viewing, Deleting
  * Users can vote for books in their book club's book list so that the book club creator can see which book should be read next.