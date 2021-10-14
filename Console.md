**Aliases:** console, cnsl, cmd
## Print
Print text at the console.
```python
console.print(string, center=False, delay=0, 
              color=color.text.white, newLine=True, 
              msBeforeDelete=0)
```
Returns **None**
## Input
Get the entered text on the console.
```python
console.input(string, center=False, delay=0, 
              color=color.text.white, newLine=True, 
              whitelist=None, limit=None)
```
Returns **str**
## Clear
Clears the console.
```python
console.clear()
console.clear(lines=1)
```
Returns **None**
## Run
Run cmd.
```python
console.run(cmd, show=False)
```
Returns **str** _(returned text)_
## Start
Start program.
```python
console.start(path)
```
Returns **window**
## Screenshot
Take a picture of the console.
```python
console.screenshot(path)
```
Returns **str** _(path)_
## Focus
Focus on the console.
```python
console.focus()
```
Returns **None**
## Unfocus
Unfocus on the console.
```python
console.unfocus()
```
Returns **None**
## Hide
Hide the console.
```python
console.hide()
```
Returns **None**
## Show
Show the console.
```python
console.show()
```
Returns **None**
## Move
Move the console.
```python
console.move(x, y)
```
Returns **None**
**Aliases:** console, cnsl, cmd
## Resize
Resize the console.
```python
console.resize(width, height)
```
Returns **None** 
## Minimize
Minimize the console.
```python
console.minimize()
```
Returns **tuple** _(size of the console)_
## Maximize
Maximize the console.
```python
console.maximize()
```
Returns **tuple** _(size of the console)_
## Title
Title of the console.
### Get title
```python
console.title
```
Returns **str** 
### Set title
```python
console.title = title
```
Returns **None** 
## Block
Lock the console (for movement/clicks).
```python
console.block(move=False, click=False)
```
Returns **None**
## Unblock
Unlock the console.
```python
console.unblock()
```
Returns **None**
## Pause
Wait for any key.
```python
console.pause(text='Press any key to continue...')
```
Returns **None**
## Args
Cmd args to the program.
```python
console.args
```
Returns **list**
## Is visible
Checks if the console is visible.
```python
console.visible
```
Returns **bool**
## Position
Position of the console.
```python
console.position
```
Returns **tuple**
## Size
Size of the console.
```python
console.size
```
Returns **tuple**
## Printed
Get all printed with `console.print()`.
```python
console.printed
```
Returns **list**