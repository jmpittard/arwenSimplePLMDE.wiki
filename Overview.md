
### Code Overview

The hydrodynamics is calculated on a grid of cells, of dimension ```nd```. These cells
contain averaged quantities of density, pressure, ```nd``` velocity
components, and "colour" (an advected scalar used as a "dye" in the
fluid).

The dimensionality and number of grid cells is specified in
constants.h by the values of ```NDIM```, ```imax```,
```jmax``` and ```kmax```. The number of advected scalars is set by
```smax```. The total number of hydrodynamic quantites per cell is
specified by ```iqmax```. A layer of "ghost" cells surrounds the
"real" cells on the grid. This layer is two cells thick, and is
necessary for handling the flow conditions at the grid
boundaries. Hence the full grid (including ghost cells) has dimensions
```imaxd * jmaxd * kmaxd``` where ```imaxd = imax + 2*nghost``` and
nghost is the number of ghost cells at each boundary (2). For 1D
calculations the user must set ```jmaxd = 0``` and ```kmaxd = 0```.
For 2D calculations the user must set ```kmaxd = 0```. Otherwise they are set so that ```jmaxd = jmax + 2*nghost``` and ```kmaxd = kmax + 2*nghost```.

The full grid (including ghost cells) is stored in the 4D array

```
P0[iqmax][kmaxd][jmaxd][imaxd]
```

which is specified in grid.h.
The extent of the grid is set by values for ```xmin```, ```xmax```,
```ymin```, ```ymax```, ```zmin``` and ```zmax```. Left-edge coordinate values
for the cells are stored in the arrays ```zxa```, ```zya``` and
```zza```. Coordinates for the cell centre and centre of mass are
stored in ```zxc, zyc, zzc``` and ```zxg, zyg, zzg```, respectively,
while cell widths are stored in ```zdx, zdy, zdz```.

In general, "i" is used in the name for an integer variable
relevant to the first dimension (and "j" and "k" for the second and
third dimension, respectively - e.g. as in ```imax```,
```jmax``` and ```kmax```). In a similar fashion, "x", "y" and "z" are
used in the names of floating-point variables - e.g. as in ```zxa```,
```zya``` and ```zza```.

The inclusive range of real cells on the grid is
irs->ire, jrs->jre, and krs->kre.

Within a grid cell, fluid variables are accessed through the following
indices:

Index | Variable
----- | --------
iqd   | density
iqu0  | 1st velocity component
iqu0+1 | 2nd velocity component (if NDIM > 1)
iqu0+2 | 3rd velocity component (if NDIM > 2)
iqe | pressure
iqal0 | first advected scalar
iqal0+smax | last advected scalar
