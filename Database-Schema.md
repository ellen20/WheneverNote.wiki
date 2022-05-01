# Database Schema

![Untitled (5)](https://user-images.githubusercontent.com/66989321/166163920-376c8d81-c4d8-4cfa-a0b8-45819218675e.png)

## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(30)    | unique, not null |
| email         | string(50)    | unique, not null |
| hashedPassword| string.binary | not null |

## `notebook table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| userId        | integer       | unique, not null |
| title         | string(50)   | not null |
* `userId` references `users` table

## `notes table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| userId        | integer       | unique, not null |
| notebookId    | integer       | unique, not null |
| title         | string(50)    | not null |
| content       | text          |
* `userId` references `users` table
* `notebookId` references `notebook` table

# Associations

+ users table
  - One to Many: user hasMany notes
  - One to Many: user hasMany notebook

+ notebook table
  - One to Many: notebook hasMany notes

