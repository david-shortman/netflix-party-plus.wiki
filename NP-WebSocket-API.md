Updated for v1.7.8

## Establishing a connection

- Open a connection to `wss://{SERVER_ID}/.netflixparty.com/socket.io/?EIO=3&transport=websocket`
- Server will respond with an [sid message]()
- Server will send a [user id message]()
  - This user id is specific to a session
- Client should send a [getServerTime message]() with the API version
- Client should send a [joinSession message]()

## Actions

### Server Time
- Client should regularly request the server time with the [getServerTime message]() to keep the connection alive
  - Server will respond a [current server time message]() that should be memorized by the client for future outgoing messages

// TODO: complete actions

// TODO: write separate pages for message structures