**Steps to reproduce**:

1. Open issue [35](https://github.com/kapoorlakshya/ffmpeg-screenrecorder/issues/35) in Chrome
2. `FFMPEG::WindowTitles.fetch 'chrome'`

This will raise `ArgumentError (invalid byte sequence in UTF-8)` because of this unsupported character being present in the text: `·`

**Workaround**

Open the browser to a blank window, fetch and use the title before navigating to the website, start the recording, and then access the web site with the "unsupported" title.