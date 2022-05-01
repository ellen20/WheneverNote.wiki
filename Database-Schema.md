# Database Schema

![Untitled (1)](https://user-images.githubusercontent.com/66989321/166163148-b602ce27-9936-439d-9ec3-667c311699f7.png)

# `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(25)    | unique, not null |
| email         | string(50)    | unique, not null |
| hashedPassword| string.binary | unique, not null |
* username, `unique: true`
* email, `unique: true`

# `notebook table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| userId        | integer       | unique, not null |
| title         | string(50)    | not null |
* `userId` references `users` table

# `notes table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| userId        | integer       | unique, not null |
| notebookId    | integer       | unique, not null |
| title         | string(50)    | not null |
* `userId` references `users` table
* `notebookId` references `notebook` table

