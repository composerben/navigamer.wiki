# Database Schema

## Users

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| username      | string        | not null          |
| email         | string        | not null, unique  |
| created_at    | datetime      | PK, not null      |
| updated_at    | datetime      | not null          |
