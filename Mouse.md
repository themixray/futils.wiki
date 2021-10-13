**Aliases:** mouse
## Scroll
Scroll the mouse wheel.
```python
mouse.scroll(x)
```
Returns **None**
## Click
Click mouse button.
```python
mouse.click(side='left')
mouse.click(side='right')
mouse.click(side='middle')
```
Returns **None**
## Position
The position of the cursor on the screen.
```python
mouse.position
```
Returns **tuple**
## Move
Move the mouse cursor.
```python
mouse.move(x, y, absolute=True, delay=100)
```
Returns **None**
## Is pressed
Checking whether the mouse button is pressed.
```python
mouse.isPressed(side='left')
mouse.isPressed(side='right')
mouse.isPressed(side='middle')
```
Returns **bool**
## Wait
Waiting for the (any) mouse button(s) to be clicked.
```python
mouse.wait(side=None)
mouse.wait(side='left')
mouse.wait(side=['right', 'middle'])
```
Returns **str** _(pressed button)_
## Block
Lock mouse for clicking.
```python
mouse.block(timeout=0)
```
Returns **None**
## Unblock
Unlock mouse for clicking.
```python
mouse.unblock()
```
Returns **None**