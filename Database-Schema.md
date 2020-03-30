## Users

| Column | Data Type | Details |
| ----------- | ----------- |----------- |
| id | Integer | not null, primary key |
| username | String | not null, indexed, unique |
| email | String | not null, indexed, unique |
| password digest | String | not null |
| session token | String | not null, indexed, unique |
| created at | Datetime | not null |
| updated at | Datetime | not null |

- *users have many routes*
- *user have many workouts*


## Routes

| Column | Data Type | Details |
| ----------- | ----------- |----------- |
| id | Integer | not null, primary key |
| route_name | String | not null, indexed, unique |
| pace | Time | not null |
| distance | Integer | not null |
| elevation | Integer | not null |
| calories_burned | Integer | not null |
| user_id | Integer | not null, indexed, unique |
| workout_id | Integer | not null, indexed, unique |
| created at | Datetime | not null |
| updated at | Datetime | not null |

- *A route belongs to a user*
- *A route belongs to a workout*

## Workouts

| Column | Data Type | Details |
| ----------- | ----------- |----------- |
| id | Integer | not null, primary key |
| workout_name | String | not null, indexed, unique |
| date | Date | not null |
| time | Time | not null |
| user_id | Integer | not null, indexed, unique |
| route_id | Integer | not null, indexed, unique |
| created at | Datetime | not null |
| updated at | Datetime | not null |

- *A workout belongs to user*
- *A workout has many routes*