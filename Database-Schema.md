# Postgres Database Schema

## Users

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string(50)    | not null, unique      |
| `email`          | string(50)    | not null, unique      |
| `hashedPassword` | binary string | not null              |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Recommendations` association
- Sequelize `hasMany` `Designers` association
- Sequelize `belongsToMany` `Designers`


## Designers

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string(50)    | not null, unique      |
| `email`          | string(50)    | not null, unique      |
| `hashedPassword` | binary string | not null              |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Recommendations` association
- Sequelize `hasMany` `Users` association
- Sequelize `belongsToMany` `Users`

## Ratings Join Table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `designerRating`| integer(5)    |                       |
| `designerId`    | integer       | not null, foreign key |
| `userId`        | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `designerId` references `Designers` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Designers` association


## Recommendations Join Table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `photos`        | text          | not null              |
| `description`   | text          |                       |
| `apparelChoice` | string(255)   | not null              |
| `designerId`    | integer       | not null, foreign key |
| `userId`        | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `designerId` references `Designers` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Designers` association