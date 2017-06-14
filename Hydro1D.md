### 1D Sod Shock Tube

This is a step-by-step introduction to run the 1D Sod shock tube test problem with Arwen. For simplicity, the GNU C++ compiler (default) is used. If you want to use another compiler, see [Configuring](Configuring).

1. Move into the Arwen code directory.

```
> cd arwenSimplePLMDE
```

2. Clean up any old files from the last compilation.

```
> make clean
```

3. Build the code. The executable file will be created in the Arwen directory.

```
> make
```

4. Run the code.

The code will print information as it runs, and finish with diagnostic information like cells/second.

```
> ./arwen
Initial time = 0; dt = 0.001936; endtime = 1
ncycle = 100; time = 0.1122; dt = 0.00108
ncycle = 200; time = 0.2202; dt = 0.001084
ncycle = 300; time = 0.3282; dt = 0.001085
ncycle = 400; time = 0.4471; dt = 0.001292
ncycle = 500; time = 0.5764; dt = 0.001334
ncycle = 600; time = 0.7083; dt = 0.001328
ncycle = 700; time = 0.8405; dt = 0.001327
ncycle = 800; time = 0.9728; dt = 0.001322
Target reached, total number of steps = 864
That took 0.04085 seconds; total number of steps = 864; cycles/s = 2.115e+04; cells/s = 2.115e+06
```

5. The code should have produced a series of .ascii files. These are
   formatted tables of the fluid variables output every 0.1 in problem
   time.

```
> ls *.ascii
sod_0000_1d_0000.ascii sod_0000_1d_0002.ascii sod_0000_1d_0004.ascii sod_0000_1d_0006.ascii sod_0000_1d_0008.ascii sod_0000_1d_0010.ascii
sod_0000_1d_0001.ascii sod_0000_1d_0003.ascii sod_0000_1d_0005.ascii sod_0000_1d_0007.ascii sod_0000_1d_0009.ascii
```

6. Plot the data in one of the .ascii files.

Any plotting software you like can be used. The following is an
example of plotting the density (2nd column in the file) using
[gnuplot](www.gnuplot.info).

```
> gnuplot
gnuplot> plot 'sod_0000_1d_0002.ascii' us 1:2 with lines
```

![Image of SOD 1D density profile](sod1d_0002_density.png)


Try plotting other variables in the .ascii files (the header indicates the type of data in each column in the file) and variables at other times (other .ascii files). You can also try making a movie by making plots using the data in every file. Compare the results with the analytical solution.

### 1D Supernova Remnant

This is a step-by-step introduction to run the 1D spherically
symmetric supernova remnant test problem with Arwen. Thermal energy
and ejecta from a supernova explosion are deposited on the grid, and
this highly pressured gas expands into the surrounding medium,
sweeping it up, and forming a supernova remnant. The remnant evolves
adiabatically and converges towards the Sedov-Taylor solution.

1. Move into the Arwen code directory.

```
> cd arwenSimplePLMDE
```

2. Clean up any old files from the last compilation.

```
> make clean
```

3. Edit the code.

In constants.h:

```
#define NDIM 1                // First, define the number of dimensions
const int imax = 1000;        // number of zones in 1st direction
const int jmax = 1;           // number of zones in 2nd direction
const int kmax = 1;           // number of zones in 3rd direction
const int smax = 1;           // total number of advected scalars (min=1)
const int cmax = 1;           // number of advected colours (min=1)
```

In setup() in setup.cpp:

```
  // 1D spherically symmetric
  lg.geom = "RTP";
  lg.ngeomx = 2;
  lg.ngeomy = 4;
  lg.ngeomz = 5;

  lg.nleftx = 0;
  lg.nlefty = 0;
  lg.nleftz = 0;

  lg.nrightx = 1;
  lg.nrighty = 1;
  lg.nrightz = 1;

  // Grid extent
  lg.xmin = 0.0;
  lg.xmax = 100.0*pc;
  lg.ymin = 0.0;
  lg.ymax = 0.0;
  lg.zmin = 0.0;
  lg.zmax = 0.0;

  ncycshow = 1000;
  ncycend = 1e9;
  nprin1d = 1e9;
  nprin2d = 1e9;
  endtime = 1.0e5*yr;
  tprin1d = 1.0e6*yr;
  tprin2d = 1.0e99;
  tprin3d = 1.0e99;
```

In setupSNR() in setup.cpp:

```
  tmin = 1.0e4;
  tmax = 1.0e9;
  
  esn = 1.0e51;      // ergs
  msn = 10.0;        // Msol
  ramb = 1.0e-24;    // g/cm^-3
  tamb = 1.0e4;      // K
  uamb = 0.0;
  avgmassamb = 1.0e-24; // g

  remapRadius = 6.0*lg.zdx[0];
  prefx = "snr";
```

4. Build the code. The executable file will be created in the Arwen directory.

```
> make
```

5. Run the code.

The code will print information as it runs, and finish with diagnostic information like cells/second.

```
> ./arwen
Initial time = 0; dt = 3.266e+04; endtime = 3.156e+12
ncycle = 1000; time = 3.48e+11; dt = 4.532e+08
ncycle = 2000; time = 8.395e+11; dt = 5.734e+08
ncycle = 3000; time = 1.535e+12; dt = 7.924e+08
ncycle = 4000; time = 2.375e+12; dt = 8.808e+08
 Adjusting dt for endtime: t = 3.156e+12; dt = 9.587e+08; endtime = 3.156e+12; new dt = 1.476e+08
Target reached, total number of steps = 4851
That took 1.922 seconds; total number of steps = 4851; cycles/s = 2524; cells/s = 2.524e+06
```

5. Plot the data in one of the .ascii files. The _0080 file is output
   at an evolutionary age of 80,000 yrs.

```
> gnuplot
gnuplot> set log y
gnuplot> unset key
gnuplot> set format y '%.1e'
gnuplot> plot [0:50][1.38e-13:1.38e-8] 'snr_0000_1d_0080.ascii' us ($1/3.085e18):3 with lines
```

![Image of SNR 1D pressure profile](snr1d_0080_pressure.png)


