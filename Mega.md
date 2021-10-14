**Aliases:** mega
## Init
Initialization a mega
``` python
mega(email=None, password=None)
```
Returns **mega**
## Used size
Get used size of mega disk.
``` python
mega.usedSize
```
Returns **int**
## Total size
Get total size of mega disk.
``` python
mega.totalSize
```
Returns **int**
## User
Get user info.
``` python
mega.user
```
Returns **dict**
## Quota
Get quota.
``` python
mega.quota
```
Returns **dict**
## Files
Get all files.
``` python
mega.files
```
Returns **list**
## Rename
Rename the file.
``` python
mega.rename(file, name)
```
Returns **None**
## Upload
Upload file to disk.
``` python
mega.upload(file)
```
Returns **None**
## Download
Download file from disk.
``` python
mega.download(file, dest_path=None, dest_filename=None)
```
Returns **None**
## Get link
Get file link.
``` python
mega.getLink(file)
```
Returns **str**
## Delete
Delete file.
``` python
mega.delete(file)
```
Returns **None**
## Remove
Deleting file and clearing trash.
``` python
mega.remove(file)
```
Returns **None**
## Move
Move file.
``` python
mega.move(file, to)
```
Returns **None**
## Create dir
Create directory.
``` python
mega.createDir(path)
```
Returns **None**
## Download link
Download file from link.
``` python
mega.downloadLink(link, dest_path=None, dest_filename=None)
```
Returns **None**
## Clear trash
Empty the trash.
``` python
mega.clearTrash()
```
Returns **None**
## Read
Read text from the file.
``` python
mega.read(file)
```
Returns **str**
## Write
Write text to the file.
``` python
mega.write(file, text)
```
Returns **None**
## Clear file
Clear a file.
``` python
mega.clearFile(file)
```
Returns **None**
## Create
Create a new file.
``` python
mega.create(file)
```
Returns **None**