Schema for Postgresql using Sequelize ORM

![alt text](https://github.com/JKLolling/Cleverse/blob/main/authenticate-me/Cleverse.png?raw=true)

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| username       | varchar   | unique, not null      |
| email          | email     | unique, not null      |
| seedData       | Boolean   |                       |
| hashedPassword | varchar   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* Sequelize `belongsToMany` `Annotations` through `AnnotationLikes` association 
* Sequelize `belongsToMany` `Comments` through `CommentLikes` association
* Sequelize `hasMany` `Annotations` association 
* Sequelize `hasMany` `Comments` association 

## Tracks

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| lyrics      | text      | not null              |
| band        | varchar   | not null              |
| title       | varchar   | not null              |
| cover       | url       | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* Sequelize `hasMany` `Annotations` association 
* Sequelize `hasMany` `Comments` association 

## Annotations

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| annotation  | text      | not null              |
| lyrics      | varchar   | not null              |
| trackId     | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `trackId` references `Tracks` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Tracks` association 
* Sequelize `belongsTo` `Users` association
* Sequelize `belongsToMany` `Users` through `AnnotationLikes` association  

## Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| commentText | varchar   | not null              |
| trackId     | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `trackId` references `Tracks` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Tracks` association 
* Sequelize `belongsTo` `Users` association 
* Sequelize `belongsToMany` `Users` through `CommentLikes` association 

## AnnotationLikes

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| userId         | integer   | not null              |
| annotationId   | integer   | not null              |
| liked          | Boolean   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* `userId` references `Users` table
* `annotationId` references `Annotations` table
* Sequelize `belongsTo` `Users` association 
* Sequelize `belongsTo` `Annotations` association 

## CommentLikes

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| userId         | integer   | not null              |
| commentId      | integer   | not null              |
| liked          | Boolean   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* `userId` references `Users` table
* `commentId` references `Comments` table
* Sequelize `belongsTo` `Users` association 
* Sequelize `belongsTo` `Comments` association 



