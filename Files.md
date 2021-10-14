**Aliases:** files, file
## Read
Read content from file.
```python
files.read(path)
```
Returns **str**
## Write
Write content to file.
```python
files.write(path, str)
```
Returns **None**
## Create
Create file.
```python
files.create(path)
```
Returns **None**
## Remove
Remove file.
```python
files.remove(path)
```
Returns **None**
## Exists
Is exists file.
```python
files.exists(path)
```
Returns **bool**
## Local dir
Directory with local file.
```python
files.localDir()
```
Returns **str**
## Files
Get all files in directory.
```python
files.files(path)
```
Returns **list**
## Convert
Convert file to another format.
```python
files.convert(path, to)
```
Returns **None**
## Create dir
Create directory.
```python
files.createDir(path)
```
Returns **None**
## Remove dir
Remove directory.
```python
files.removeDir(path)
```
Returns **None**
## Added file
Get path to added file from pyinstaller.
```python
files.addedFile(path)
```
Returns **str**
## Copy file
Copy file.
```python
files.copy(path, to)
```
Returns **str**
## Move file
Move file.
```python
files.move(path, to)
```
Returns **str**
## Import library
Import file as object.
```python
files.importLibrary(path)
```
Returns **object**
## Create shortcut
Create shortcut to file.
```python
files.createShortcut(path, target, workdir=None)
```
Returns **None**