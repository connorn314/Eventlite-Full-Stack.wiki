# Schema

### `users`

| column name | data type | details |
| ---- | ------ | ----- |
| id | string | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |


### `events`

| column name | data type | details |
| ---- | ------ | ----- |
| id | string | not null, primary key |
| author_id | string | not null, indexed |
| title | string | not null, indexed |
| description | string |  |
| location | string | not null, indexed |
| event_date | datetime | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |


### `likes`

| column name | data type | details |
| ---- | ------ | ----- |
| id | string | not null, primary key |
| event_id | string | not null, indexed, unique [liker_id] |
| liker_id | string | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### `follows`

| column name | data type | details |
| ---- | ------ | ----- |
| id | string | not null, primary key |
| creator_id | string | not null, indexed, unique [follower_id]|
| follower_id | string | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |





