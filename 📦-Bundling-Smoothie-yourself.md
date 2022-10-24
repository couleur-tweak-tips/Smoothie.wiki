If you don't want to use my zipped pack of portable VapourSynth and Python, and all it's dependencies, here's some useful information for you to get started:

## 🐍 pip packages
* [DearPyGui ](https://github.com/hoffstadt/DearPyGui) - to make a graphical user interface (UPDATE: unused)
* [yaspin](https://github.com/pavdmyt/yaspin) - for the nice spinner to wait while it indexes your clips
* [tkinter](https://docs.python.org/3/library/tkinter.html) for the file open dialog
* [pywin32](https://github.com/davidmarble/pywin/) for changing window position / stay on top behavior
* [pyyaml](https://pypi.org/project/PyYAML/) to parse and dump the YAML config
* [PyTaskbar](https://github.com/somePythonProgrammer/PyTaskbar) - progress bar in taskbar

## 🍃VapourSynth
You can get our modified versions in `/src/plugins/`, here's their original source
scripts:
* `adjust` - for basic color correction, haven't implemented it yet nor do I know it's author
* [filldrops](https://github.com/JJKylee/Filter-Scripts/blob/main/VapourSynth/filldrops.py)
* [havsfunc](https://github.com/HomeOfVapourSynthEvolution/havsfunc) for it's `ChangeFPS` function and InterFrame2 script
* [msvfunc](https://github.com/HomeOfVapourSynthEvolution/mvsfunc) needed by `havsfunc`
* [weighting](https://github.com/siveroo/HFR-Resampler/blob/master/Weights.py) (formally Weights)
plugins:
* [mvtools2](https://github.com/dubhater/vapoursynth-mvtools): interpolation and rsmb stuff
* [svpflow1 & 2](https://github.com/bjaan/smoothvideo/blob/main/SVPflow_LastGoodVersions.7z): frame interpolation
* [vs-frameblender](https://github.com/couleurm/vs-frameblender): does the frame blending, wow
* [ffms2](https://github.com/FFMS/ffms2): to import input clips

Will update this later if dependencies grow/change