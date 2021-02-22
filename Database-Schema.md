Schema for Postgresql using Sequelize ORM

![alt text](https://github.com/JKLolling/Cleverse/blob/main/Cleverse.png?raw=true)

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

## ProductMakers

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `productId` references `Products` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Products` association 
* Sequelize `belongsTo` `Users` association 

## Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| comment     | varchar   | not null              |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `productId` references `Products` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Products` association 
* Sequelize `belongsTo` `Users` association 
* Sequelize `belongsToMany` `Users` through `CommentLikes` association 

## CommentLikes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| commentId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `commentId` references `Comments` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Comments` association 
* Sequelize `belongsTo` `Users` association 

## ProductLikes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* `productId` references `Products` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Products` association 
* Sequelize `belongsTo` `Users` association 
