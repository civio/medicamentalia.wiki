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

And using a bash file like this:

    $ #!/bin/bash
    $ mkdir white
    $ for i in *.png
    $ do
    $   convert "$i" -background white -alpha remove white/"$i"
    $ done

### Generate a video from image sequence

We use [ffmpeg](http://ffmpeg.org/) to generate a video from our image sequence.
To install ffmpeg: 

    $ brew install ffmpeg

We use [this ffpmeg settings](https://www.virag.si/2015/06/encoding-videos-for-youtube-with-ffmpeg/) to encode a video for Youtube:

    $ ffmpeg -i map-polio-frames/white/map-polio-frame-%04d.png -codec:v libx264 -filter:v "setpts=0.4*PTS" -crf 21 -bf 2 -flags +cgop -pix_fmt yuv420p -codec:a aac -strict -2 -b:a 384k -r:a 48000 -movflags faststart map-polio.mp4

We use the filter `setpts` in order to [speed up the video](https://trac.ffmpeg.org/wiki/How%20to%20speed%20up%20/%20slow%20down%20a%20video).