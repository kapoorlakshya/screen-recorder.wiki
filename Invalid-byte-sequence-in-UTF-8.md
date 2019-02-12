**Steps to reproduce**:

1. Open issue [35](https://github.com/kapoorlakshya/ffmpeg-screenrecorder/issues/35) in Chrome
2. `FFMPEG::WindowTitles.fetch 'chrome'`

This will raise `ArgumentError (invalid byte sequence in UTF-8)` because of unsupported characters being present in the text.

**Workarounds**

1. Manually copy-paste the output from `#fetch` as input.

2. Second workaround is to open or switch to a web page with a clean title, start the recording, and then switch back to the window title with unsupported characters.