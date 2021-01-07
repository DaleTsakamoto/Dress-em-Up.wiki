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
| `image`         | text          | not null, foreign key |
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


## Images Table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `bucket`        | string        | not null              |
| `key`           | string        |                       |
| `userId`        | integer       | not null, foreign key |
| `requestId`     | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `requestId` references `Requests` table
- `imageId` references `Images` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Request` association
- Sequelize `hasOne` `Uploads` association


## Uploads Table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | bigint        | not null, primary key |
| `file_name`     | string        |                       |
| `image_id`      | UUID          |                       |
| `thumbnail_id`  | UUID          |                       |
| `imageModeId`   | integer       | foreign key           |
| `requestId`     | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `imageModeId` references `Images` table
- Sequelize `belongsTo` `Images` association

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
