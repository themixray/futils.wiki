**Aliases:** keyboard, keys
## Keys
All existing keys on the keyboard.
```python
keyboard.keys
```
Returns **list**
## Press
Presses the specified key.
```python
keyboard.press(key)
```
Returns **None**
## Release
Release the specified key.
```python
keyboard.release(key)
```
Returns **None**
## Click
Click the specified key.
```python
keyboard.click(key, delay=0)
```
Returns **None**
## Write
Press the keys according to the text.
```python
keyboard.write(text, delay=100)
```
Returns **None**
## Is pressed
Checks if the key is pressed.
```python
keyboard.isPressed(key)
```
Returns **bool**
## Wait
Wait for (any) key/keys
```python
keyboard.wait(key=None)
keyboard.wait(key=key0)
keyboard.wait(key=[key1,key2])
```
Returns **str** _(pressed key)_
## Block
Lock all keys for pressing.
```python
keyboard.block(timeout=0)
```
Returns **None**
## Unblock
Unlock all keys for pressing.
```python
keyboard.unblock()
```
Returns **None**