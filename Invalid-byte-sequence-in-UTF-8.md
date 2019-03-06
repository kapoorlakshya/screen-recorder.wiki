**Steps to reproduce**:

1. Open issue [35](https://github.com/kapoorlakshya/ffmpeg-screenrecorder/issues/35) in Chrome
2. `FFMPEG::WindowTitles.fetch 'chrome'`

This will raise `ArgumentError (invalid byte sequence in UTF-8)` because of an unsupported character (`·`) being present in the title: `Invalid byte sequence in UTF 8 · kapoorlakshya/ffmpeg-screenrecorder Wiki`

**Workaround**

Open the browser to a blank window, fetch and use the title before navigating to the website, start the recording, and then access the web site with the "unsupported" title.