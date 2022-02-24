![BN Schema](https://user-images.githubusercontent.com/55429132/155572471-e5a6d480-4c9f-45c2-8915-17d08c5bd1e1.png)

## `Users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| username  | string | unique, not null |
| email  | email | unique, not null |
| first_name  | string | |
| last_name  | string  | | 
| dob  | string | | 
| is_online  | boolean | no null | 
| password  | binary | not null |
| updated_at  | timestamp | not null |
| created_at  | timestamp | not null |
* `first_name`, `last_name`, `dob` columns intended for future feature implementations.

## `Book Clubs`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string | not null |
| description  | text  | |
| host_id  | integer  | foreign key, not null |
| image_url  | text  | |
| capacity  | integer  | not null |
| is_public | boolean  | defaults to true |
| updated_at  | timestamp | not null |
| created_at  | timestamp | not null |
* `host_id` references `Users` table (id)
* `is_public` is intended for future feature implementations.

## `Books`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| title  | string | not null |
| author  | string | not null |
| synopsis | text | |
| image_url  | text  | |
| isbn13  | string  | |
| original_title | string  | |
| language | string  | not null |
| publication_year | integer  | |
| pages | integer  | |
| updated_at  | timestamp | not null |
| created_at  | timestamp | not null |

## `Book Club Members`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| book_club_id  | integer | primary key, foreign key, not null |
| user_id  | integer | primary key, foreign key, not null |
| status  | integer  | not null |
| updated_at  | timestamp | not null |
| created_at  | timestamp | not null |
* `book_club_id` references `Book Clubs` table (id)
* `user_id` references `Users` table (id)
* `book_club_id` and `user_id` form a composite primary key
* `status` is intended for a future implementation.

## `Book Club Books`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| book_club_id  | integer | primary key, foreign key, not null |
| book_id  | integer  | foreign key, foreign key, not null |
| added_by_id  | integer  | foreign key, not null |
| status  | integer  | not null |
| updated_at  | timestamp | not null |
| created_at  | timestamp | not null |
* `book_club_id` references `Book Clubs` table (id)
* `book_id` references `Books` table (id)
* `added_by_id` references `Book Club Books` table (id)
* `book_club_id` and `book_id` form a composite primary key

## `Book Club Chatrooms`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | integer  | not null |
| description  | integer  | |
| book_club_id  | integer  | foreign key, not null |
* `book_club_id` references `Book Clubs` table
* `description` column is intended for a future implementation.


## `Chatroom Messages`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| body  | text  | not null |
| user_id  | integer  | foreign key, not null |
| chatroom_id  | integer  | foreign key, not null |
* `user_id` references `Users` table
* `chatroom_id` references `Book Club Chatrooms` table