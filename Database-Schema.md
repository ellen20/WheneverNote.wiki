# Database Schema

![Untitled (4)](https://user-images.githubusercontent.com/66989321/166163892-16d1d44d-a6af-4eb7-a6ef-7095de7c0cbe.png)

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

