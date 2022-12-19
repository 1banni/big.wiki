### Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
- index on username, email, session_token
- unique:true for username, email, session_token
- has_many likes
- has_many dislikes
- has_many bookmarks
- has_many comments

### Articles
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| author_id   | bigint    | not null, indexed, foreign key |
| body        | text      | not null                       |
| form        | text      | not null                       |
| category1   | text      | not null                       |
| category2   | text      |                                |
| category3   | text      |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- index on author_id
- author_id references users
- belongs_to author

### Comments Table
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| body        | text      | not null                       |
| user_id     | bigint    | not null, indexed, foreign key |
| article_id  | bigint    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- user_id references users
- article_id references articles
- belongs_to article
- belongs_to user


### Likes, Dislikes, and Bookmarks Tables
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key |
| article_id  | bigint    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- user_id references users
- article_id references articles
- belongs_to article
- belongs_to user



