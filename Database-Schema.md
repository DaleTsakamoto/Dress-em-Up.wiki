# Postgres Database Schema

## Users table (User/Designer)

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string(50)    | not null              |
| `email`          | string(50)    | not null, unique      |
| `userType`       | boolean       | not null              |
| `hashedPassword` | binary string | not null              |
| `avatar`         | string(255)   |                       |
| `bio`            | text          |                       |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- unique index on `username`
- unique index on `email`
- userType user = true, designer = false
- Sequelize `hasMany` `Recommendations` association
- Sequelize `hasMany` `Ratings` association
- Sequelize `hasMany` `Requests` association
- Sequelize `belongsToMany` `Users` associations through `Ratings`, `Recommendations`, `Requests`; NOTE: `foreignKey` should point to the `id` of the perspective of the `User` _being examined for the relationship_, so 
  ```
  Users.belongsToMany(models.Users, {through: Ratings, as: "designer", foreignKey: "userId", otherKey: "designerId"});
  Users.belongsToMany(models.Users, {through: Ratings, as: "user", foreignKey: "designerId", otherKey: "userId"});
  Users.belongsToMany(models.Users, {through: Recommendations, as: "designer", foreignKey: "userId", otherKey: "designerId"});
  Users.belongsToMany(models.Users, {through: Recommendations, as: "user", foreignKey: "designerId", otherKey: "userId"});
  Users.belongsToMany(models.Users, {through: Requests, as: "designer", foreignKey: "user", otherKey: "designer"});
  Users.belongsToMany(models.Users, {through: Requests, as: "user", foreignKey: "designer", otherKey: "user"});
  ```

## Ratings Join Table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `designerRating`| integer(5)    |                       |
| `userId`        | integer       | not null, foreign key |
| `designerId`    | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `designerId` references `Users` table
- Sequelize `belongsTo` `Users` association


## Requests Join Table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `imageId`       | integer       | not null, foreign key |
| `description`   | text          |                       |
| `apparelChoice` | string(255)   | not null              |
| `userId`        | integer       | not null, foreign key |
| `designerId`    | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `designerId` references `Users` table
- `imageId` references `Images` table
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Images` association


## Recommendations Join Table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `name`          | text          | not null              |
| `hyperlinks`    | text          | not null              |
| `apparelChoice` | string(255)   | not null              |
| `userId`        | integer       | not null, foreign key |
| `designerId`    | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `designerId` references `Users` table
- Sequelize `belongsTo` `Users` association


## Images Table
| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `requestId`     | integer       | not null, foreign key |
| `name`          | string(255)   | not null              |
| `imageId`       | bigint        | not null              |
| `thumbnailId`   | bigint        |                       |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `request` references `Requests` table
- Sequelize `belongsTo` `Requests` association