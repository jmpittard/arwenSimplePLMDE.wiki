### Including FITS output

To include FITS (Flexible Image Transport System) data output, download and install the cfitsio library from [HEASARC](https://heasarc.gsfc.nasa.gov/fitsio/fitsio.html). Add to the Makefile the following commands:

```
CFLAGS = -I/<header directory>
```

and

```
LIB = -L/<library directory> -lcfitsio
```

where ```<header directory>``` is the directory containing the FITS header files (e.g. fitsio.h), and ```<install directory>``` is the directory containing the FITS library file (libcfitsio.a).
