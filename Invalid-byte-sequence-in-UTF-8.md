**Steps to reproduce**:

1. Open issue [35](https://github.com/kapoorlakshya/ffmpeg-screenrecorder/issues/35) in Chrome
2. `FFMPEG::WindowTitles.fetch 'chrome'`

This will raise `ArgumentError (invalid byte sequence in UTF-8)` because of unsupported characters being present in the text.

**Workarounds**

1. Manually copy-paste the output from `#fetch` as input.

2. Second workaround is to open the browser, fetch and use the title before navigating to the website, start the recording, and then access the web site with the "unsupported" title.

**Possible Fix**

https://thoughtbot.com/blog/fight-back-utf-8-invalid-byte-sequences