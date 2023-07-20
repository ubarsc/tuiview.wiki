One of the features of TuiView is the ability to provide images, and specify display options from the command line. The command line options (available by typing `tuiview --help`) are:

```
usage: tuiview [-b BANDS] [-c] [-g] [-r] [-p name] [-n] [-l minVal maxVal] [-s] [--hist] [--stretchfromtext STRETCHFROMTEXT]
               [--stretchfromgdal STRETCHFROMGDAL] [--noplugins] [--separate] [--goto GOTO] [-v VECTORS]
               [--vectorlayer VECTORLAYERS] [--vectorsql VECTORSQLS] [--vectorlabel VECTORLABELS] [-t SAVEDSTATE] [-h]
               [filenames ...]

positional arguments:
  filenames

options:
  -b BANDS, --bands BANDS
                        comma seperated list of bands to display
  -c, --colortable      Apply color table to image
  -g, --greyscale       Display image in greyscale
  -r, --rgb             use 3 bands to create RGB image
  -p name, --pseudocolor name
                        Display image using a pseudocolor ramp
  -n, --nostretch       do no stretch on data
  -l minVal maxVal, --linear minVal maxVal
                        do a linear stretch between two values (eg '-l 0 10'). Pass 'stats' for statistics
  -s, --stddev          do a 2 standard deviation stretch
  --hist                do a histogram stretch
  --stretchfromtext STRETCHFROMTEXT
                        Load stretch and lookup table from text file
  --stretchfromgdal STRETCHFROMGDAL
                        Load stretch and lookup table from GDAL file that contains saved stretch and lookup table
  --noplugins           Don't load plugins
  --separate            load multiple files into separate windows
  --goto GOTO           Zoom to a location. Format is: 'easting,northing,factor' where factor is meters per window pixel.
  -v VECTORS, --vector VECTORS
                        overlay vector file on top of all rasters. Can be specified multiple times
  --vectorlayer VECTORLAYERS
                        vector layer name(s) to use with --vector. Can't be specified if --vectorsql is used. Can be specified
                        multiple times - once for each vector
  --vectorsql VECTORSQLS
                        vector SQL statement(s) to use with --vector. Can't be specified if --vectorlayer is used. Can be specified
                        multiple times - once for each vector
  --vectorlabel VECTORLABELS
                        Vector attributes to label. Can be specified multiple times - once for each vector
  -t SAVEDSTATE, --savedstate SAVEDSTATE
                        path to a .tuiview file with saved viewers state
  -h, --help            Show this message and exit
```

## Examples ##
To load bands 3, 4 and 2 of an image as an RGB composite, using a standard deviation stretch the following command may be used.
```bash
tuiview --rgb --bands 3,4,2 --stddev imageA.kea
```

To load only a single band the 'greyscale' option may be used instead:
```bash
tuiview --greyscale --bands 3 --stddev imageA.kea
```

A linear stretch may be used, with minimum and maximum values provided e.g.,
```bash
tuiview --greyscale --bands 1 --linear -20 -5 imageA_dB.kea
```

Multiple images can be specified, by default they will be loaded to the same window, separate windows may be requested using the 'separate option' e.g.,:
```bash
tuiview --greyscale --bands 3 --stddev --separate imageA.kea imageB.kea imageC.kea
```