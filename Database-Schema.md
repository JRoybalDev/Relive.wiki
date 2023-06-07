# **Database Diagram**

<img width="742" alt="airbnb_dbdiagram" src="https://github.com/ExcuseMeImJack/Relive/assets/118242834/5cc4b504-6450-4cd1-9e64-03292f4bdd1c">

# **Database Schema**

## `users`

| column name | data type | details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| first_name       | string    | not null,                 |
| last_name        | string    | not null                  |
| username         | string    | not null, unique          |
| email            | string    | not null, unique          |
| hashed_password  | string    | not null,                 |
| profile_image    | string    | not null,                 |
| created_at       | timestamp | not null                  |
| updated_at       | timestamp | not null                  |

## `Spot`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| ownerid     | integer   | not null, foreign key |
| address     | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| country     | string    | not null              |
| lat         | decimal   | not null             |
| lng         | decimal   | not null             |
| name        | string    | not null              |
| price       | decimal   | not null             |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


* `owner_id` references `users` table

## `SpotImages`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| spotId        | integer   | not null, foreign Key |
| url           | string    | not null              |
| preview       | boolean   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `spotId` references `Spots` table

## `Reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| ownerId       | integer   | not null, foreign key          |
| spotId        | integer   | not null, foreign key          |
| review        | string    | not null                       |
| star          | integer   | not null                       |
| created_at    | timestamp | not null                       |
| updated_at    | timestamp | not null                       |

* `ownerId` references `owner` table
* `spotId` references `Spots` table


## `ReviewImages`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| reviewId      | integer   | not null, foreign key          |
| userId        | integer   | not null                       |
| url           | string    | not null                       |
| created_at    | timestamp | not null                       |
| updated_at    | timestamp | not null                       |

* `userId` references `owner` table
* `reviewId` references `Reviews` table

## `Bookings`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| SpotId        | integer   | not null, foreign key          |
| user_id       | integer   | not null, foreign key          |
| startDate     | date      | not null, foreign key          |
| endDate       | date      | not null, foreign key          |
| created_at    | timestamp | not null                       |
| updated_at    | timestamp | not null                       |

* `userId` references `owner` table
* `spotId` references `Spots` table