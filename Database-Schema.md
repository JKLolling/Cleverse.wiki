Schema for Postgresql using Sequelize ORM

![alt text](https://github.com/JKLolling/Cleverse/blob/main/Cleverse.png?raw=true)

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| username       | varchar   | unique, not null      |
| email          | email     | unique, not null      |
| hashedPassword | varchar   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* Sequelize `belongsToMany` `Annotations` through `annotationLikes` association 
* Sequelize `belongsToMany` `Comments` through `commentLikes` association
* Sequelize `hasMany` `Annotations` association 
* Sequelize `hasMany` `Comments` association 

## Products

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| productName | varchar   | not null              |
| description | text      |                       |
| defaultImg  | url       | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* Sequelize `belongsToMany` `Users` through `ProductMakers` association 
* Sequelize `hasMany` `Comments` association  
* Sequelize `belongsToMany` `Users` through `ProductLikes` association
* Sequelize `hasMany` `ProductPhotos` 

## ProductPhotos

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| productId      | integer   | not null              |
| productPicture | url       |                       |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* `productId` references `Products` table
* Sequelize `belongsTo` `Products` association 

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
