
## Socket.io
Create server before the tests start and create socket before each test.
```javascript
beforeEach((done) => {
  socket = io.connect(`http://[localhost]:3001`, {
    'reconnection delay': 0,
    'reopen delay': 0,
    'force new connection': true,
    transports: ['websocket'],
  });
  socket.on('connect', () => {
    done();
  });
});

afterEach((done) => {
  // Cleanup
  if (socket.connected) {
    socket.disconnect();
  }
  done();
});

afterAll((done) => {
  httpServer.close();
  done();
});
```

### ✔️ Login 
Send the `LOGIN` event to the server with `username`.
```javascript
socket.emit('LOGIN', { username: "test" });
```
wait for the `success` event and check if given `username` is the same as in the response.
```javascript
socket.once('LOGIN_SUCCESS', (data) => {
  expect(data.username).toBe("test");
  done();
});
```
Send another `LOGIN` event but without `username` and expect `LOGIN_ERROR` event.
```javascript
socket.emit('LOGIN');
socket.once('LOGIN_ERROR', (data) => {
  expect(data.text).toBe("invalid username");
  done();
});
```
