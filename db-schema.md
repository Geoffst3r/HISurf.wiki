![image](https://github.com/Geoffst3r/HISurf/blob/main/images/Database-Schema.PNG)
## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string(255)   | not null, unique      |
| email          | string(255)   | not null, unique      |
| hashedPassword | string.binary | not null              |

## Surfboards

| Column name | Data Type    | Details               |
|-------------|--------------|-----------------------|
| id          | int          | not null, primary key |
| description | text         | not null              |
| image | string(255)         |               |
| size | int | not null |
| location | string(50) | not null |
| ownerId      | int          | not null, foreign key |

* `ownerId` references `Users` table

## Rentals

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| date       | timestamp      | not null              |
| surfboardId    | int       | not null, foreign key |
| userId | int | not null, foreign key |

* `surfboardId` references `Surfboards` table
* `userId` references `Users` table

## Reviews

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| rating   | int       | not null |
| description    | text | not null              |
| surboardId      | int       | not null, foreign key |
| userId | int | not null, foreign key|

* `surfboardId` references `Surfboards` table
* `userId` references `Users` table