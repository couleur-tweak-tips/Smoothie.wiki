### Frame blending
- enabled - whether or not the output video's frames will be blended into a lower but smoother video, this is exactly like AE/PP's frame blending, Vegas' smart resample or FFmpeg's temporal mix (tmix) but much faster
- output fps - the framerate the video will get blended down to (60FPS most of the time)
- intensity - amount of motion blur (0 = no blur, 1 = fully blend every frame together, 1+ = more blur/ghosting)
- weighting - opaity 

### interpolation
- enabled - whether or not the input video file will be interpolated to a higher fps
- fps - fps that the input file will be interpolated to (before blending)
- speed - default is 'medium' - how much accuracy you wish to sacrifice for a higher interpolating speed, works like a charm if your input clips are already 240+FPS (options: medium, fast, faster, fastest)
- tuning - default is 'weak' (options: film, animation, weak, smooth)
- algorithm - default is 23 (options: 2,13,23)
- gpu - enables gpu accelerated rendering (likely slower)
  [Interpolation settings are explained further here](https://www.spirton.com/uploads/InterFrame/InterFrame2.html)

### encoding
- process: what's the name of the ffmpeg executable you're using (most likely just 'ffmpeg')
- args: ffmpeg encoding arguments e.g `-c:v libx265 preset -slow -crf 20`, also supports video filters (`-vf`)

### misc
- deduplicate - removes duplicate frames and generates new interpolated frames to take their place (using ``filldrops.py``)
- folder - redirect all output videos to a specific folder, empty by default
- container - output extension, default is '.MP4'

## Recommended settings for gameplay footage:
### Config options
- blur amount - the higher fps you frame blend to, the higher you can set this value without it looking too blurry. Nothing higher than 1.0 at 30FPS, you can go up to 1.75 at 60FPS and for 120FPS you can try 3.0 and above..
- interpolated fps - to make good frames with SVP you'll need your input FPS clip to have at the very least 120FPS
- interpolation settings - defaults

### timescale
- input - timescale of the input video file (will be sped up/slowed down accordingly)
- output - timescale of the output video file