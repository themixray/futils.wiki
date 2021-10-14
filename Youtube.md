**Aliases:** youtube, yt
## Get
Get video object.
``` python
youtube.get(link)
```
Returns **video**
***
Parameters
``` python
youtube.video.link
youtube.video.shortLink
youtube.video.id
youtube.video.title
youtube.video.description
youtube.video.preview
youtube.video.views
youtube.video.duration
youtube.video.createdAt
youtube.video.rating

youtube.video.author
youtube.video.author.name
youtube.video.author.id
youtube.video.author.link
youtube.video.author.avatar
youtube.video.author.getLastVideo()

youtube.video.download(on_progress_callback=lambda x: None,
                     on_complete_callback=None, proxies=None,
                     fps=None, res=None, resolution=None,
                     mime_type=None, type=None, subtype=None,
                     file_extension=None, abr=None, bitrate=None,
                     video_codec=None, audio_codec=None, only_audio=None,
                     only_video=None, progressive=None, adaptive=None,
                     is_dash=None, custom_filter_functions=None,
                     output_path=None, filename=None, filename_prefix=None,
                     skip_existing=True, timeout=None, max_retries=0)
```
### Search
Search videos at the youtube.
``` python
youtube.search(text, limit=15)
```
returns **list**