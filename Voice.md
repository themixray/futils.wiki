**Aliases:** voice, oooo
## Speak
Speak text.
### To the speakers
```python
voice.speak(text)
```
Returns **None**
### To the file
```python
voice.speakToFile(text, filename, speak=False)
```
Returns **None**
## Listen
Listen voice from the microphone.
```python
voice.listen(language="ru-RU")
```
Returns **str**
## Recognize
Recognize voice from the file.wav.
```python
voice.recognize(filename)
```
Returns **str**