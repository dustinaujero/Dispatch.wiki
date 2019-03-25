### Users
|     name       |      data     |     details      |
|     :---       |      :---     |     :---         |
| id             | integer       | not null         |
| email          | string        | not null, unique |
| username       | string        | not null, unique | 
| password_digest| string        | not null         |
| session_token  | string        | not null         |
| img_url        | string        | not null         |
| created_at     | string        | not null         |
| updated_at     | string        | not null         |

* User's `email` is private and only used for login
* User's `username` is public and used to find friends
* Users are initialized with a random default profile picture

*** 

### User-Alias Join Table
|     name       |      data     |     details           |
|     :---       |      :---     |     :---              |
| id             | integer       | not null              |
| user_id        | integer       | not null, foreign key |
| channel_id     | integer       | not null, foreign key |
| alias          | string        | not null              |

* Users can have an `alias` within a channel
* `alias` will be defaulted to user's username
* Index on [user_id, channel_id] to avoid multiple aliases

***

### Servers

|     name       |      data     |     details      |
|     :---       |      :---     |     :---         |
| id             | integer       | not null         |
| server_name    | string        | not null         |
| owner_id       | integer       | not null         |
| img_url        | string        | not null         |
| created_at     | string        | not null         |
| updated_at     | string        | not null         |

* Servers are initialized with a random default profile picture

***

### Server-Moderator Join Table 

|     name       |      data     |     details           |
|     :---       |      :---     |     :---              |
| id             | integer       | not null              |
| moderator_id   | integer       | not null, foreign key |
| server_id      | integer       | not null, foreign key |
| created_at     | string        | not null              |
| updated_at     | string        | not null              |

* Servers can have multiple moderators
* Index on [moderator_id, server_id] to avoid redundant information 

*** 

### Channels

|     name       |      data     |     details           |
|     :---       |      :---     |     :---              |
| id             | integer       | not null              |
| channel_name   | integer       | not null              |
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
| body           | text          | not null              |
| created_at     | string        | not null              |
| updated_at     | string        | not null              |