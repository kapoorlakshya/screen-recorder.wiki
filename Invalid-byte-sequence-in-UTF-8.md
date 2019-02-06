**Steps to reproduce**:

1. Open issue [35](https://github.com/kapoorlakshya/ffmpeg-screenrecorder/issues/35) in Chrome
2. `FFMPEG::WindowTitles.fetch 'chrome'`

This will raise `ArgumentError (invalid byte sequence in UTF-8)`. We could perform `encode('UTF-8')` ([source](https://thoughtbot.com/blog/fight-back-utf-8-invalid-byte-sequences)) on the retrieved title, but I am not sure if `ffmpeg` wants an exact match on the title.

**Workaround**

Workaround is to open or switch to a web page with a clean title, start the recording, and then switch back to the window title with unsupported characters.