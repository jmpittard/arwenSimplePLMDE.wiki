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

3. Build the code. The executable file will be created in the Arwen
   directory. The 1D Sod shock tube problem is the default problem. A
   region of high pressure on the left of the grid abuts a region of
   lower pressure. To the left of the interface the density and
   pressure are both unity, while to the right they are 0.125 and 0.1
   respectively. The grid has 100 cells and spans from x=0 to x=1.0.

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

3. Edit the code so that the variables/parameters have the values indicated.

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

  problem = "SNR";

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

6. Plot the data in one of the .ascii files. The _0080 file is output
   at an evolutionary age of 80,000 yrs. An interior shock at r=28 pc
   is propogating outwards through the remnant.

```
> gnuplot
gnuplot> set log y
gnuplot> unset key
gnuplot> set format y '%.1e'
gnuplot> plot [0:50][1.38e-13:1.38e-8] 'snr_0000_1d_0080.ascii' us ($1/3.085e18):3 with lines
```

![Image of SNR 1D pressure profile](snr1d_0080_pressure.png)


### 1D Wind Blown Bubble

This is a step-by-step introduction to run the 1D spherically
symmetric wind blown bubble (WBB) test problem with Arwen. A
continuous wind blows from the origin and sweeps up the surrounding
interstellar medium (ISM), forming a WBB. The bubble evolves
adiabatically. The bubble volume is dominated by shocked wind material
at almost constant pressure and density, and the bubble develops a
characteristic structure containing unshocked (freely expanding) wind
material, shocked wind material, shocked ISM material, and undisturbed
ISM material. These regions are separated by a reverse shock, a
contact discontinuity, and a forward shock, respectively.

1. Move into the Arwen code directory.

```
> cd arwenSimplePLMDE
```

2. Clean up any old files from the last compilation.

```
> make clean
```

3. Edit the code so that the variables/parameters have the values indicated.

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

  problem = "WBB";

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
  lg.xmax = 10.0*pc;
  lg.ymin = 0.0;
  lg.ymax = 0.0;
  lg.zmin = 0.0;
  lg.zmax = 0.0;

  ncycshow = 1000;
  ncycend = 1e9;
  nprin1d = 1e9;
  nprin2d = 1e9;
  endtime = 1.0e5*yr;
  tprin1d = 1.0e4*yr;
  tprin2d = 1.0e99;
  tprin3d = 1.0e99;
```

In setupWBB() in setup.cpp:

```
  tmin = 1.0e4;
  tmax = 1.0e9;

  stars[0].mdot = 1.0e-6*msol/yr;
  stars[0].vinf = 2.0e8;
  stars[0].xpos = 0.0;
  stars[0].ypos = 0.0;
  stars[0].zpos = 0.0;

  ramb = 1.0e-24;    // g/cm^-3
  tamb = 1.0e4;      // K
  uamb = 0.0;
  avgmassamb = 1.0e-24; // g

  remapi = 6;

  mapWind(false);

```

In star.h:

```
  nstars = 1;
```

4. Build the code. The executable file will be created in the Arwen directory.

```
> make
```

5. Run the code.

The code will print information as it runs, and finish with diagnostic information like cells/second.

```
> ./arwen
Initial time = 0; dt = 3828; endtime = 3.156e+12
ncycle = 1000; time = 5.488e+10; dt = 5.682e+07
ncycle = 2000; time = 1.125e+11; dt = 5.683e+07
ncycle = 3000; time = 1.701e+11; dt = 5.675e+07
ncycle = 4000; time = 2.277e+11; dt = 5.672e+07
ncycle = 5000; time = 2.853e+11; dt = 5.673e+07
 Adjusting dt for tprin1d: t = 3.155e+11; dt = 5.677e+07; tprin1d = 3.156e+11; new dt = 3.56e+07
ncycle = 6000; time = 3.429e+11; dt = 5.673e+07
ncycle = 7000; time = 4.004e+11; dt = 5.671e+07
ncycle = 8000; time = 4.58e+11; dt = 5.673e+07
ncycle = 9000; time = 5.155e+11; dt = 5.679e+07
ncycle = 10000; time = 5.731e+11; dt = 5.673e+07
ncycle = 11000; time = 6.306e+11; dt = 5.673e+07
 Adjusting dt for tprin1d: t = 6.311e+11; dt = 5.673e+07; tprin1d = 3.156e+11; new dt = 8.2e+06
ncycle = 12000; time = 6.881e+11; dt = 5.684e+07
ncycle = 13000; time = 7.456e+11; dt = 5.682e+07
ncycle = 14000; time = 8.032e+11; dt = 5.682e+07
ncycle = 15000; time = 8.607e+11; dt = 5.684e+07
ncycle = 16000; time = 9.182e+11; dt = 5.672e+07
 Adjusting dt for tprin1d: t = 9.467e+11; dt = 5.675e+07; tprin1d = 3.156e+11; new dt = 1.136e+07
ncycle = 17000; time = 9.757e+11; dt = 5.681e+07
ncycle = 18000; time = 1.033e+12; dt = 5.673e+07
ncycle = 19000; time = 1.091e+12; dt = 5.677e+07
ncycle = 20000; time = 1.148e+12; dt = 5.684e+07
ncycle = 21000; time = 1.206e+12; dt = 5.682e+07
 Adjusting dt for tprin1d: t = 1.262e+12; dt = 5.683e+07; tprin1d = 3.156e+11; new dt = 4.808e+07
ncycle = 22000; time = 1.263e+12; dt = 5.682e+07
ncycle = 23000; time = 1.321e+12; dt = 5.684e+07
ncycle = 24000; time = 1.378e+12; dt = 5.681e+07
ncycle = 25000; time = 1.436e+12; dt = 5.673e+07
ncycle = 26000; time = 1.493e+12; dt = 5.677e+07
ncycle = 27000; time = 1.551e+12; dt = 5.685e+07
 Adjusting dt for tprin1d: t = 1.578e+12; dt = 5.774e+07; tprin1d = 3.156e+11; new dt = 4.551e+07
ncycle = 28000; time = 1.608e+12; dt = 5.674e+07
ncycle = 29000; time = 1.666e+12; dt = 5.684e+07
ncycle = 30000; time = 1.723e+12; dt = 5.674e+07
ncycle = 31000; time = 1.781e+12; dt = 5.685e+07
ncycle = 32000; time = 1.838e+12; dt = 5.679e+07
 Adjusting dt for tprin1d: t = 1.893e+12; dt = 5.865e+07; tprin1d = 3.156e+11; new dt = 5.643e+06
ncycle = 33000; time = 1.896e+12; dt = 5.673e+07
ncycle = 34000; time = 1.953e+12; dt = 5.671e+07
ncycle = 35000; time = 2.011e+12; dt = 5.684e+07
ncycle = 36000; time = 2.068e+12; dt = 5.679e+07
ncycle = 37000; time = 2.126e+12; dt = 5.676e+07
ncycle = 38000; time = 2.183e+12; dt = 5.674e+07
 Adjusting dt for tprin1d: t = 2.209e+12; dt = 5.856e+07; tprin1d = 3.156e+11; new dt = 3.278e+07
ncycle = 39000; time = 2.241e+12; dt = 5.673e+07
ncycle = 40000; time = 2.298e+12; dt = 5.673e+07
ncycle = 41000; time = 2.356e+12; dt = 5.673e+07
ncycle = 42000; time = 2.413e+12; dt = 5.673e+07
ncycle = 43000; time = 2.471e+12; dt = 5.673e+07
 Adjusting dt for tprin1d: t = 2.524e+12; dt = 5.835e+07; tprin1d = 3.156e+11; new dt = 5.679e+07
ncycle = 44000; time = 2.528e+12; dt = 5.674e+07
ncycle = 45000; time = 2.586e+12; dt = 5.676e+07
ncycle = 46000; time = 2.643e+12; dt = 5.68e+07
ncycle = 47000; time = 2.701e+12; dt = 5.684e+07
ncycle = 48000; time = 2.758e+12; dt = 5.685e+07
ncycle = 49000; time = 2.816e+12; dt = 5.672e+07
 Adjusting dt for tprin1d: t = 2.84e+12; dt = 5.675e+07; tprin1d = 3.156e+11; new dt = 8.085e+06
ncycle = 50000; time = 2.873e+12; dt = 5.675e+07
ncycle = 51000; time = 2.931e+12; dt = 5.681e+07
ncycle = 52000; time = 2.988e+12; dt = 5.685e+07
ncycle = 53000; time = 3.046e+12; dt = 5.673e+07
ncycle = 54000; time = 3.103e+12; dt = 5.678e+07
 Adjusting dt for endtime: t = 3.156e+12; dt = 5.671e+07; endtime = 3.156e+12; new dt = 1.714e+07
 Adjusting dt for tprin1d: t = 3.156e+12; dt = 1.714e+07; tprin1d = 3.156e+11; new dt = 1.714e+07
Target reached, total number of steps = 54910
That took 17.91 seconds; total number of steps = 54910; cycles/s = 3065; cells/s = 3.065e+06
```

6. Plot the data in one of the .ascii files. The _0008 file is output
   at an evolutionary age of 80,000 yrs. The reverse shock is at
   r=2pc, the contact discontinuity is at r=7pc, and the forward shock
   is at r=9pc.

```
> gnuplot
gnuplot> set log y
gnuplot> unset key
gnuplot> set format y '%.1e'
gnuplot> plot [0:10][1.0e-28:1.0e-22] 'wbb_0000_1d_0008.ascii' us ($1/3.085e18):2 with lines
```

![Image of WBB 1D density profile](wbb1d_0008_density.png)
