**Aliases:** window
## Init
Initialization a window.
```python
window(name)
window(hwnd)
```
Returns **window**
## Screenshot
Take a picture of the window.
```python
window.screenshot(path)
```
Returns **str** _(path)_
## Focus
Focus on the window.
```python
window.focus()
```
Returns **None**
## Unfocus
Unfocus on the window.
```python
window.unfocus()
```
Returns **None**
## Hide
Hide the window.
```python
window.hide()
```
Returns **None**
## Show
Show the window.
```python
window.show()
```
Returns **None**
## Move
Move the window.
```python
window.move(x, y)
```
Returns **None**
## Resize
Resize the window.
```python
window.resize(width, height)
```
Returns **None** 
## Minimize
Minimize the window.
```python
window.minimize()
```
Returns **tuple** _(size of the window)_
## Maximize
Maximize the window.
```python
window.maximize()
```
Returns **tuple** _(size of the window)_
## Title
Title of the window.
```python
window.title
```
Returns **str** 
## Block
Lock the window (for movement/clicks).
```python
console.block(move=False, click=False)
```
Returns **None**
## Unblock
Unlock the window.
```python
console.unblock()
```
Returns **None**
## Is visible
Checks if the window is visible.
```python
window.visible
```
Returns **bool**
## Position
Position of the window.
```python
window.position
```
Returns **tuple**
## Size
Size of the window.
```python
window.size
```
Returns **tuple**
## Program ID
Get pid.
```python
window.pid
```
Returns **int**
## HWND
Get HWND.
```python
window.hwnd
```
Returns **int**
## Mouse
Interacting with the window with the mouse.
### Click
Click on the window relative to its position.
```python
window.mouse.click(x, y, side='left')
```
[About mouse click](https://github.com/themixray/futils/wiki/Mouse#click)

Returns **int**
### Position
Get the mouse position relative to the window position.
```python
window.mouse.position
```
Returns **tuple**