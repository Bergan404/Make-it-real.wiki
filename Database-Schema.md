Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Posts` association
- Sequelize `hasMany` `Comments` association

## `Posts`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `postTitle`       | string   | not null                       |
| `description`          | text    |                        |
| `highLights`          | string    | not null                |
| `listPicture`          | string    | not null                |
| `price`          | string    | not null                    |
| `userId`           | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `userId` references `Users` table
- index on `userId`
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Comments` association

## `Comments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `postId`      | integer   | not null, indexed, foreign key |
| `body`       | string    | not null                       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `postId` references `Posts` table
- unique index on `[postId, userId]`
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Posts` association

## `Shopping Cart`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `postId`      | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `postId` references `Posts` table
- unique index on `[postId, userId]`
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Posts` association