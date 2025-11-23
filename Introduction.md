# This wiki introduces the concept behind Vesper/Pipistrelle/Kol recorded Binary Files.

***

Recordings are split into separate binary files containing metadata as well as data in form of series vector raw values. Files are named in following convention:
XY.bin where X is the number of the file in sequence starting with 0 and Y is an alphabet letter indicating type of data.

`For example: 2U.bin is audio file 2nd in sequence since recording started.`

Note:  
Decoding of the data is a 2-stage process consisting of:
1. [Parsing](https://github.com/ASD-Alexander-Schwartz-Developments/Vesper-Binary-Parse/wiki/Parsing) - splitting binary files into separate data series binaries having their respected timestamps extracted from the file metadata to its name.
2. [Decoding](https://github.com/ASD-Alexander-Schwartz-Developments/Vesper-Binary-Parse/wiki/Decoding) - translating the data series binary files into respected data series files in the correlated physical units.

