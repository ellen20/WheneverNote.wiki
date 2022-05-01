# Database Schema

![Untitled (3)](https://user-images.githubusercontent.com/66989321/166163506-24ed2672-6b9b-48d8-bec2-dd6e0396c546.png)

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

