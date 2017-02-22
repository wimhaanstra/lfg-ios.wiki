The iOS client relies heavily on the websocket connection to show the requests made, in realtime.

## Setting up the connection
The websocket connection can be set up to: `wss://lfg.pub/cable`. We use SSL to encrypt all data communications, so also the websocket connection.

It is important that the `Origin` header is set to `https://lfg.pub`.

## Connecting to channels
LFG Pub hosts so called *channels* for each game. The channel is named after the `permalink` of the game. You can connect to the channel by using the following JSON object.

```
{
  "command": "subscribe",
  "identifier": "{
                    \"channel\":\"RequestChannel\",
                    \"activity\":\"<permalink>\"
                 }"
}
```

Yup, the `identifier` field is a **string** instead of a JSON object.