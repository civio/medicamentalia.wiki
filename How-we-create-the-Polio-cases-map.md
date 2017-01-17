### Get Polio cases data

We use the `generate_csv.sh` bash file in Box to generate .csv files from OMS excel files.
The resulting file is added to `assets/data/diseases-polio-cases.csv`.

### Get world map data

We use our [fork](https://github.com/civio/world-atlas) of Mike Bostock's [World Atlas TopoJSON](https://github.com/topojson/world-atlas) to get TopoJSON world files in order to draw a world map.

### Set Polio cases position at the map



### Get map animation as an image sequence

To create an image sequence ...
We need to set a white background instead of a transparent one in all .png files.
So we do that with [Imagemagick](https://www.imagemagick.org/script/index.php): 

    $ brew install imagemagick
    $ convert map-polio-frame-*.png -background white -alpha remove map-polio-frame-white-*.png

### Generate a video from image sequence

We use [ffmpeg](http://ffmpeg.org/) to generate a video from our image sequence.
To install ffmpeg: 

    $ brew install ffmpeg