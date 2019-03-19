If you are using `xvfb` or `xvfb-run` on Linux to run your tests in headless mode, you can simply pass in the display or `--server-num` as the `input` value to capture the video.

#### xvfb-run

```
xvfb-run --server-args=":1 -ac -screen 0 1024x768x24"
```

The `x24` after the resolution refers to the color depth and is important. The captured video may be black without this.

#### Opts

```ruby
opts = { input:     ':1',
         output:    'recording.mkv',
         framerate: 15.0 }
```

Alternatively, you can use the [Xvfb](https://github.com/mits87/Xvfb) gem.