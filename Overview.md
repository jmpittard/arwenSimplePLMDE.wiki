
### Code Overview

The hydrodynamics is calculated on a grid of cells, of dimension ```nd```. These cells
contain averaged quantities of density, pressure, ```nd``` velocity
components, and "colour" (an advected scalar used as a "dye" in the
fluid).

#### constants.h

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

#### grid.h

The full grid (including ghost cells) is stored in the 4D array

```
P0[iqmax][kmaxd][jmaxd][imaxd]
```

which is specified in grid.h.
The extent of the grid is set by values for ```xmin```, ```xmax```,
```ymin```, ```ymax```, ```zmin``` and ```zmax```. Left-edge coordinate values
for the cells are stored in the arrays ```zxa[]```, ```zya[]``` and
```zza[]```. Coordinates for the cell centre and centre of mass are
stored in ```zxc[], zyc[], zzc[]``` and ```zxg[], zyg[], zzg[]```, respectively,
while cell widths are stored in ```zdx[], zdy[], zdz[]```.

In general, "i" is used in the name for an integer variable
relevant to the first dimension (and "j" and "k" for the second and
third dimension, respectively - e.g. as in ```imax```,
```jmax``` and ```kmax```). In a similar fashion, "x", "y" and "z" are
used in the names of floating-point variables - e.g. as in ```zxa[]```,
```zya[]``` and ```zza[]```.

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

#### setup.cpp

The geometry of the grid (cartesian, cylindrical polar, or spherical
polar), the boundary conditions, and the nature of the problem are all
specified in setup.cpp. The geometry is specified through setting
appropriate values of ```geom```, ```ngeomx```, ```ngeomy``` and
```ngeomz```. Allowed values are:

Geometry | geom | ngeomx | ngeomy | ngeomz
-------- | ---- | ------ | ------ | ------
Cartesian | XYZ | 0 | 0 | 0
Cylindrical polar | ZRP | 0 | 1 | 3
Spherical polar | RTP | 2 | 4 | 5

Cartesian geometry is currently supported up to 3D, cylindrical polar
up to 2D, and spherical polar (RTP = "R-Theta-Phi") only in 1D.

The left and right boundary conditions for each grid dimension are specified through setting values for
```nleftx```, ```nrightx```, ```nlefty```, ```nrighty```, ```nleftz```
and ```nrightz```. Allowed values are:

Boundary Value | Type
-------------- | ----
0 | Reflecting
1 | Inflow/outflow (zero gradients)
2 | Fixed inflow
3 | Periodic
4 | Outflow only (no inflow allowed)

The output frequency of 1D, 2D and 3D data files is controlled by the
values of ```nprin1d```, ```nprin2d``` and ```nprin3d```, and
```tprin1d```, ```tprin2d``` and ```tprin3d```. The former 3 control
the number of cycles or steps that the code advances between
successive output, while the latter specify the time interval. It is
usual for data output to either be after a set number of steps (in
which case set ```tprin1d``` etc. to a large value (e.g. 1.0e99) to
avoid output), or to occur after a set time interval (in
which case set ```nprin1d``` etc. to a large value (e.g. 1e7) to
avoid output). The simulation will continue to run until it has taken
```ncycend``` steps or the simulation time, ```t```, reaches
```endtime```. As the simulation runs it will output the step number,
the time and timestep every ```ncycshow``` steps.

The user specifies a particular value for ```problem``` in setup(). At
the end of setup() the code calls an appropriate function
(e.g. ```setupSOD()``` for the SOD shock-tube problem).

