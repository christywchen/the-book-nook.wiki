## Account Creation, Login, and Activation
* **Creation & Activation**: As an unregistered and unauthorized user, I want to be able to sign up for an account from the site's homepage.
  * On the signup page, I would like to enter my basic information, including login email and password, to create an account.
    * I would like to get logged in automatically after signing up and be redirected to a page where I can browse books and book clubs. 
      * So I can start joining book clubs and adding books to the book clubs I've joined.
  * If my signup information is invalid, I would like to be informed of my validation failures and be given the form again with my valid entries repopulated. For security, the password is not repopulated.
   * This way, I don't need to refill the form data unless it is necessary.

* **Login**: As a registered but unauthorized user, I want to be able to log in to the site via a login form.
  * On the login page, I would like to enter my email and password to log in.
    * I would like to redirected to my dashboard automatically upon successful completion of the login form.
      * So I can immediately access the book clubs I've joined.
  * If I enter invalid data, I would like to be informed of my validation failures and be given the form again with the email repopulated if it is correct. For security, the password is not repopulated.
    * This way, I don't need to refill the form data unless it is necessary.

* **Logout**: Once I've logged in, I want to log out a log out button on the navigation bar. While on any page of the site: I would like to be able to log out of my account and be redirected to a splash page. 
  * So that I can easily log out to keep my information secure. 

* **Authenticated Users**: If I am already authenticated and logged in, if I navigate to the root of the site, I will automatically get redirected to my dashboard. 
  * If I am not authenticated already and try to access any parts of the site that are restricted to logged in users, I will be redirected to a page that asks me to log in or sign up.

## Key Feature: Book Clubs
As a logged in user, I want to be able to join a book club or create a book club of my own.

* **Creating Book Clubs**: I want to click a link that can take me to a form to create a book club. I can add information such as my book club's name, a description, and the club's capacity.
  * Once I create a book club, I will be the first person in my book club and a link to the book club will populate on my dashboard. I will be able to immediately access the General and Spoilers chatroom, which are automatically generated for my book club upon book club creation.
  * At this point, I or any other book club members can start adding books to the book club's book list or begin chatting in the book club chatrooms.
 
* **Viewing & Joining Book Clubs**: If I am just looking to join a book club and become its member, I can browse a list of book clubs and find one that I would like to join. 
  * Once I join, I will also get a link to the book club and it's chatrooms on my dashboard.
  * At this point, I can start adding books to the book club's book list or begin chatting in the book club chatrooms.

* **Update Book Clubs**: As a book club creator, I can access a form where I can edit information about my book club, including its name, description, and capacity.
  * I will not be able to decrease my club capacity past the current number of users in the book club.

* **Delete Book Clubs**: As a book club creator, I will have access to a link that allows me to delete any book club I've created.
  * When I click the delete button, I will get a confirmation popup that verifies whether or not I want to delete it, as it is not reversible.
  * Once I've deleted the book club, information such as its member list, book list, chatrooms, and chatroom messages will all be deleted.

## Key Feature: Book Club Books
As a logged in user, I want to be able to add books to my book club's reading list, see what other books are already on the list, update the book's read status, and delete the book from my book club.

* **Adding Books to Book Clubs:** I want to browse the site's database and find books to suggest to my book club.
  * I can go to a book's details page and select the book club I want to add the book to. I also want to see if it is already on my book club's reading list.
  * I can also add a book to the site database if the book I want to add to my book club's book list doesn't already exist. Once I've added a book, it is available for all users to see and add to their book clubs.

* ** Viewing Book Club Books:** On my user dashboard, I can select a book club I am a part of and see which books have been added to my book club's reading list.

* **Updating Book Club Books**: If I am the book club's creator, I want to be able to update the book's read status if my book club has read it or is reading it.
  * That way, not just anyone can mess with our reading list status.

* **Deleting Books from Book Clubs**: If I am the book club's creator or the member who added the book, I want to be able to delete a book from our reading list.
  * That way, books can be removed if the user changes their mind about the book suggestion, or if the admin decides to clean up the book's reading list by removing books.

## Additional Feature: Book Voting
* **Books**: As a logged in user, I want to be able to add new books to the site's database. I want to be able to see the book I've added as well as all other books in an organized fashion on the site. I also want to be able to update a book's information if it looks incorrect or out of date.
* **Book Club Membership**: As a logged in user, I want to be able to join and leave book clubs.
* **Book Voting**: For any book club that I am a part of, I want to be able to vote for a book to move it up my book's reading list priority. 
  * This way, my fellow book club members and I can democratically choose the next book for us to read.