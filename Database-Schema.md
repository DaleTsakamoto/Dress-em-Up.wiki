# Postgres Database Schema

## Users table (User/Designer)

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string(50)    | not null              |
| `email`          | string(50)    | not null, unique      |
| `hashedPassword` | binary string | not null              |
| `avatar`         | string(255)   |                       |
| `bio`            | text          |                       |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Recommendations` association
- Sequelize `hasMany` `Ratings` association
- Sequelize `hasMany` `Requests` association

## Designers table (Designers)

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string(50)    | not null              |
| `email`          | string(50)    | not null, unique      |
| `hashedPassword` | binary string | not null              |
| `avatar`         | string(255)   |                       |
| `bio`            | text          |                       |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Recommendations` association
- Sequelize `hasMany` `Ratings` association
- Sequelize `hasMany` `Requests` association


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
- Sequelize `belongsToMany` `Users` association
- Sequelize `belongsToMany` `Designers` association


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
- Sequelize `belongsToMany` `Users` association
- Sequelize `belongsToMany` `Designers` association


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
- Sequelize `belongsToMany` `Users` association
- Sequelize `belongsToMany` `Designers` association
