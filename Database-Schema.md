## Users

| Column | Data Type | Details |
| ----------- | ----------- |----------- |
| id | Integer | not null, primary key |
| username | String | not null, indexed, unique |
| first_name | String | not null, unique |
| last_name | String | not null, unique |
| gender | String |  
| location | String | 
| birthday | Date | 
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
| estimated_move_time | String | not null |
| transportation | String | not null |
| distance | Float | not null |
| elevation | Integer | not null |
| athlete_id | Integer | not null, indexed, unique |
| image_url | String |
| created at | Datetime | not null |
| updated at | Datetime | not null |

- *A route belongs to a user*
- index ["route_name", "athlete_id"]

## Workouts

| Column | Data Type | Details |
| ----------- | ----------- |----------- |
| id | Integer | not null, primary key |
| title | String | not null, indexed, unique |
| date | Date | not null |
| time | Time | not null |
| sport | String | not null |
| description | String | not null |
| distance | String | not null |
| user_id | Integer | not null, indexed, unique |
| created at | Datetime | not null |
| updated at | Datetime | not null |

- *A workout belongs to user*
