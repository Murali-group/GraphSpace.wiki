### WebSocket Implementation
Websockets have been implemented using the [channels](https://github.com/django/channels) with with Redis backend. When a page is loaded we [create](https://github.com/melvin15may/GraphSpace/blob/e%23264/graphspace/consumers.py#L10) a socket connection between the client and the server, by [subscribing to a group](https://github.com/melvin15may/GraphSpace/blob/e%23264/graphspace/consumers.py#L18). The group is named after the user's unique ID (**Remember** the group name should only contain alphanumerics, hyphen and period hence use [websocket_group_name](https://github.com/melvin15may/GraphSpace/blob/e%23264/graphspace/utils.py#L78) function before assigning the unique ID as the group name).

### Add websocket functionality to any model
This is a 3 step process:
1. Create a [sqlalchemy ORM Mapper event](http://docs.sqlalchemy.org/en/latest/orm/events.html#mapper-events). Mapper events provide hooks into critical sections of the mapper, including those related to object instrumentation, object loading, and object persistence. Here is an [example](https://github.com/melvin15may/GraphSpace/blob/e%23264/applications/notifications/models.py#L103) of a hook for OwnerNotification models's after_create method.
2. Within these hook, add a call to [send_message](https://github.com/melvin15may/GraphSpace/blob/e%23264/graphspace/signals.py#L7) function. This function has 3 arguments:

    1. _group_name_: the unique ID (email ID) of the user
    2. _type_: type of communication/message. e.g. type=notification for sending notification over websockets
       This will be used to identify the message on the client side
    3. _message_: message in JSON format
3. Add code ([here](https://github.com/melvin15may/GraphSpace/blob/e%23264/static/js/main.js#L160)) to handle this new type of message on client side.