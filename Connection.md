**Aliases:** connection, connect, communication
## Server
### Init
Initialization a server.
```python
connection.server(port, ngrokToken='', ngrokPath='')
```
Returns **server**
### Start
Start a server.
```python
connection.server.start(thread=True, callback=None)
```
Returns **tuple** _(ip, port)_
***
Example of callback.
```python
def callback(text):
    print(f'The client sent "{text}"')
    return (b'example', [25, {'hello world': True}, 2.01]) # Send a data to the client
```
### Stop
Stop a server.
```python
connection.server.stop()
```
Returns **None**
## Client
### Init
Initialization a client.
```python
connection.client(ip, port)
```
Returns **client**
### Send
Send a data to the server.
```python
connection.client.send(data)
```
Returns **data**