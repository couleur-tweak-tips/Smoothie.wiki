### Frame blending
- enabled - whether or not the output video's frames will be blended into a lower but smoother video, this is exactly like AE/PP's frame blending, Vegas' smart resample or FFmpeg's temporal mix (tmix) but much faster
- amount - amount of motion blur (0 = no blur, 1 = fully blend every frame together, 1+ = more blur/ghosting)
- output fps - the framerate the video will get blended down to (60FPS most of the time)
### interpolation
- interpolate - whether or not the input video file will be interpolated to a higher fps
- interpolated fps - fps that the input file will be interpolated to (before blending)
- speed - default is 'medium' - how much accuracy you wish to sacrifice for a higher interpolating speed, works like a charm if your input clips are already 240+FPS (options: medium, fast, faster, fastest)
- tuning - default is 'weak' (options: film, animation, weak, smooth)
- algorithm - default is 23 (options: 2,13,23)
  [Interpolation settings are explained further here](https://www.spirton.com/uploads/InterFrame/InterFrame2.html)

### timescale
- input timescale - timescale of the input video file (will be sped up/slowed down accordingly)
- output timescale - timescale of the output video file
- adjust timescaled audio pitch - will pitch shift audio when sped up/slowed down

### rendering
- gpu - enables gpu accelerated rendering (likely slower)
- deduplicate - removes duplicate frames and generates new interpolated frames to take their place (using ``filldrops.py``)
- custom ffmpeg filters - custom ffmpeg flags (video filters and encoding args)

## Recommended settings for gameplay footage:
### Config options
- blur amount - the higher fps you render in, the higher you can set this value without it looking too blurry. Nothing higher than 1.0 at 30FPS, you can go up to 1.75 at 60FPS and for 120FPS you can try 3.0 to 5.0
- interpolated fps - to make good frames with SVP you'll need your input FPS clip to have at the very least 120FPS
- interpolation settings - defaults

### Limiting smearing
Using blur on 60fps footage results in clean motion blur, but occasionally leaves some smearing artifacts. To remove these artifacts, higher framerate source footage can be used. Recording with software such as OBS at framerates like 120/180fps will result in a greatly reduced amount of artifacting and much better looking interpolated frames.

### Preventing unsmooth output
If your footage contains duplicate frames then occasionally blurred frames will look out of place, making the video seem unsmooth at points. The 'deduplicate' option will automatically fill in duplicated frames with interpolated frames to prevent this from happening. This will only affect micro stutters, don't expect this to magically recover your clips, but will smoothen up if you had a little bit of encoding lag on OBS (e.g at ~0.5%) while recording
