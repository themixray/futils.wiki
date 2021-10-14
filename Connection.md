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
    return 'hello world' # Send a variable to the client
                         # It can be a bool/int/string/bytes/list/dict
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
# It can be a bool/int/string/bytes/list/dict
```
Returns **data** _(bool/int...)_