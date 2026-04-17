# GET_SELECTED_OBJECTS Action
The GET_SELECTED_OBJECTS action contains the following information:
* The type of action (GET_SELECTED_OBJECTS)
* Optional: The `close` key (close the connection after sending the message)

#### Example
```json
{
  "action": "GET_SELECTED_OBJECTS",
  "close": true
}
```

#### Example Response

```json
{
  "status": "successful",
  "response": "1,1,2,285,3,135,155,1;1,1,2,315,3,135,155,1,21,1004;1,1,2,345,3,135,155,1,21,1004;1,1,2,345,3,105,155,1,21,1004;1,1,2,315,3,105,155,1,21,1004;1,1,2,285,3,105,155,1,21,1004;"
}
```
You will receive a string of your selected objects in the editor, then close the connection.

You can learn about object string on [boomlings.dev](https://boomlings.dev/resources/client/level-components/level-string#object-string) and learn how the object props work on [gd-info-explorer](https://flowvix.github.io/gd-info-explorer/props)