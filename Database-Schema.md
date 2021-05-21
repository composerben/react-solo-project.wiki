# Database Schema

## Users

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| username      | string        | not null, unique  |
| email         | string        | not null, unique  |
|hashedPassword | string        | not null          |
|biography      | string        | not null          |
| created_at    | datetime      | not null          |
| updated_at    | datetime      | not null          |

## Albums

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| name          | string        | not null          |
| email         | string        | not null, unique  |
| releaseDate   | int           | not null          |
|genre          | string        | not null          |
|userId         | int           | not null, FK      |
| created_at    | datetime      | not null          |
| updated_at    | datetime      | not null          |

* ```userId``` references ```users``` table

## Songs

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| name          | string        | not null          |
| userId        | int           | not null, FK      |
| albumId       | int           | not null, FK      |
| created_at    | datetime      | not null          |
| updated_at    | datetime      | not null          |

* ```userId``` references ```users``` table
* ```albumId``` references ```albums``` table
