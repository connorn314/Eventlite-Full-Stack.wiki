# Schema

### `users`

| column name | data type | details |
| ---- | ------ | ----- |
| id | bigint | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `has_many events`
* `has_many likes`
* `has_many follows`
* `has_many followers`
* `has_many tickets`

### `events`

| column name | data type | details |
| ---- | ------ | ----- |
| id | bigint | not null, primary key |
| author_id | bigint | not null, indexed, foreign key |
| title | string | not null, indexed |
| description | string |  |
| location | string | not null, indexed |
| event_date | datetime | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `author_id` references `users`
* `has_many tickets`
* `belongs_to creator`
* `has_many likes`


### `tickets`

| column name | data type | details |
| ---- | ------ | ----- |
| id | bigint | not null, primary key |
| event_title | string | not null, primary key |
| event_id | bigint | not null, indexed, foreign key |
| owner_id | bigint | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `event_id` references `events`
* `owner_id` references `users`
* `belongs_to event`
* `belongs_to user`

### `likes`

| column name | data type | details |
| ---- | ------ | ----- |
| id | bigint | not null, primary key |
| event_id | bigint | not null, indexed, unique [liker_id], foreign key |
| liker_id | bigint | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `event_id` references `events`
* `liker_id` references `users`
* `belongs_to event`
* `belongs_to user`

### `follows`

| column name | data type | details |
| ---- | ------ | ----- |
| id | bigint | not null, primary key |
| creator_id | bigint | not null, indexed, unique [follower_id], foreign key|
| follower_id | bigint | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `creator_id` references `users`
* `follower_id` references `users`
* `belongs_to event_creator`
* `belongs_to user`





