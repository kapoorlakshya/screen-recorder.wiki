This topic will help you capture a specific monitor in a multi-monitor setup.

If you have two screens running at `1920x1080`, the total resolution is `3840x1080`. In this case, you can record the second screen from pixel `1921` to `3840`.

#### Microsoft Windows (gdigrab)

```ruby
advanced: { offset_x: 1921, offset_y: 0, video_size: '1920x1080' }
ScreenRecorder::Desktop.new(output: 'recording.mkv', advanced: advanced)
```

#### Linux (x11grab)

```ruby
advanced:  { video_size: '1920x1080' }
ScreenRecorder::Desktop.new(input: ':0.0+1920,0', output: 'recording.mkv', advanced: advanced)
```