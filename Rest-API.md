# Rest API

* Get chats list: `GET /chats`

* Get chats with unread messages: `GET /chats?unread=true`

* Get chat by id: `GET /chats/{id}`

* Get N last messages: `GET /chats/{id}?limit=N`

* Create chat: `POST /chats/create` BODY: JSON

* Send message: `POST /chats/{id}` BODY: JSON

