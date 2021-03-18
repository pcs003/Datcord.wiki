# Postgres Database Schema

## `users`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`birthdate`|date|not null|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

* has_many `owned_servers`
* has_many `server_memberships`
* has_many `channel_messages`
* has_many `private messages`


---


## `servers`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed|
|`owner_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `owner_id`
* `owner_id` references `users`

* belongs_to `user`
* has_many `channels`
* has_many `members`


---


## `server_members`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`member_id`|integer|not null, indexed, foreign key|
|`server_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `member_id`
* index on `server_id`
* 'member_id` references `users`
* `server_id` references `servers`

* belongs_to `server`
* belongs_to `user`


---


## `channels`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`server_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `server_id`
* `server_id` references `servers`

* belongs_to `server`
* has_many `messages`


---


## `channel_messages`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`author_id`|integer|not null, indexed, foreign key|
|`channel_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `author_id`
* index on `channel_id`
* `author_id` references `users`
* `channel_id` references `channels`

* belongs_to `channel`
* belongs_to `user`


---


## `private_messages`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`sender_id`|integer|not null, indexed, foreign key|
|`recipient_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `sender_id`
* index on `recipient_id`
* `sender_id` references `users`
* `recipient_id` references `users`

* belongs_to `sender`
* has_one `recipient`
