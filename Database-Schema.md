# Database Schema

## Users

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| username      | string        | not null          |
|hashedPassword | string        | not null          |
| email         | string        | not null, unique  |
| created_at    | datetime      | not null          |
| updated_at    | datetime      | not null          |

## Games

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| gameName      | string        | not null, unique  |
| releaseDate   | datetime      | not null          |
| developer     | string        | not null          |
| status        | string        |                   |
| imgUrl        | string        | not null          |
| created_at    | datetime      | not null          |
| updated_at    | datetime      | not null          |

## Platforms

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| name          | string        | not null, unique  |

## GameToPlatforms

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| gameId        | int           | not null, FK      |
| platformId    | int           | not null, FK      |
* ```gameId``` references ```games``` table
* ```platformId``` references ```platforms``` table

## Reviews

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| gameId        | int           | not null, FK      |
| userId        | int           | not null, FK      |
| rating        | int           | not null          |
| review        | text          | not null          |
| created_at    | datetime      | not null          |
| updated_at    | datetime      | not null          |
* ```gameId``` references ```games``` table
* ```userId``` references ```users``` table

## Gameshelves

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| name          | string        | not null, unique  |
| userId        | int           | not null, FK      |
* ```userId``` references ```users``` table

## GameToGameshelves

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| gameshelfId   | int           | not null, FK      |
| gameId        | int           | not null, FK      |
* ```gameshelfId``` references ```gameshelves``` table
* ```gameId``` references ```games``` table

## Statuses

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
|    userId     | int           | not null, FK      |
| gameId        | int           | not null, FK      |
| status        | string        | not null          |
