### Get Polio cases data

### Get world map data

### Set Polio cases position at the map

### Get map animation as an image sequence

### Generate a video from image sequence

We use [ffmpeg](http://ffmpeg.org/) to generate a video from our image sequence.
To install ffmpeg:
- Download it from [ffmpeg site](http://ffmpeg.org/download.html) & extract it
- We need YASM dependency:
   - Download source from [YASM site](http://yasm.tortall.net/Download.html) & extract it
   - `cd yasm-1.3.0`
   - Configure & build: `./configure && make -j 4 && sudo make install`
- `cd ffmpeg-3.2.2`
- Configure: `./configure``
- Make: `make`
- Install: `sudo make install`