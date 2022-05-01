# Database Schema

![Untitled (2)](https://user-images.githubusercontent.com/66989321/166163463-c4551b1c-0da5-4e86-bfce-0a9824940466.png)

# `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(50)    | unique, not null |
| email         | string(50)    | unique, not null |
| hashedPassword| string.binary | unique, not null |
* username, `unique: true`
* email, `unique: true`

# `notebook table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| userId        | integer       | unique, not null |
| title         | string(100)    | not null |
* `userId` references `users` table

# `notes table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| userId        | integer       | unique, not null |
| notebookId    | integer       | unique, not null |
| title         | string(50)    | not null |
| content       | text          |
* `userId` references `users` table
* `notebookId` references `notebook` table

