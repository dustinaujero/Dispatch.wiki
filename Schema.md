### Users
|     name       |      data     |     details      |
|     :---       |      :---     |     :---         |
| id             | integer       | not null         |
| username       | string        | not null, unique |
| password_digest| string        | not null         |
| session_token  | string        | not null         |
| alias          | string        | not null         | 
| img_url        | string        | not null         |
| created_at     | string        | not null         |
| updated_at     | string        | not null         |

* users can have an `alias` or nickname

***

### Servers

|     name       |      data     |     details      |
|     :---       |      :---     |     :---         |
| id             | integer       | not null         |
| server_name    | string        | not null         |
| img_url        | string        | not null         |
| created_at     | string        | not null         |
| updated_at     | string        | not null         |

***

### Server-Moderator Join Table 

|     name       |      data     |     details           |
|     :---       |      :---     |     :---              |
| id             | integer       | not null              |
| moderator_id   | integer       | not null, foreign key |
| server_id      | integer       | not null, foreign key |
| created_at     | string        | not null              |
| updated_at     | string        | not null              |

* servers can have multiple moderators
* index on [moderator_id, server_id] to avoid redundant information 

*** 

### Channels

|     name       |      data     |     details           |
|     :---       |      :---     |     :---              |
| id             | integer       | not null              |
| server_id      | integer       | not null, foreign key |
| created_at     | string        | not null              |
| updated_at     | string        | not null              |

***

### Messages

|     name       |      data     |     details           |
|     :---       |      :---     |     :---              |
| id             | integer       | not null              |
| user_id        | integer       | not null, foreign key |
| channel_id     | integer       | not null, foreign key |
| body           | text          | not null, foreign key |
| created_at     | string        | not null              |
| updated_at     | string        | not null              |