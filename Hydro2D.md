### 2D Sod Shock Tube

This is a step-by-step introduction to run the 2D Sod shock tube test problem with Arwen. For simplicity, the GNU C++ compiler (default) is used. If you want to use another compiler, see [Configuring](Configuring).

1. Move into the Arwen code directory.

```
> cd arwenSimplePLMDE
```

2. Clean up any old files from the last compilation.

```
> make clean
```

3. Edit the code so that the variables/parameters have the values
   indicated. The high pressure and low pressure regions have the same
   pressure and density values as in the 1D test, but now the
   high pressure region is located in the bottom left of the grid and
   the interface is curved. The grid contains 100x100 cells over a size
   x=[0.0,1.0], y=[0.0,1.0]. The edge of the high pressure region has a radius
   of 0.5 from the origin.

   In constants.h:

```
#define NDIM 2                // First, define the number of dimensions

const int imax = 100;         // number of zones in 1st direction
const int jmax = 100;         // number of zones in 2nd direction
```

   In setup() in setup.cpp:

```
  problem = "SOD";

  lg.geom = "XYZ";
  lg.ngeomx = 0;
  lg.ngeomy = 0;
  lg.ngeomz = 0;

  lg.nleftx = 0; // reflecting
  lg.nlefty = 0;
  lg.nleftz = 0;

  lg.nrightx = 0;
  lg.nrighty = 0;
  lg.nrightz = 0;

  lg.xmin = 0.0;
  lg.xmax = 1.0;
  lg.ymin = 0.0;
  lg.ymax = 1.0;

  ncycshow = 1000;
  ncycend = 1e9;
  nprin1d = 1e9;
  nprin2d = 1e9;
  nprin3d = 1e9;
  endtime = 5.0;
  tprin1d = 0.1;
  tprin2d = 1.0e99;
  tprin3d = 1.0e99;
```

4. Build and run the code.

```
> make
```

   The code will print information as it runs, and finish with diagnostic information like cells/second.

```
> ./arwen
Initial time = 0; dt = 0.001936; endtime = 5
ncycle = 1000; time = 1.117; dt = 0.001125
ncycle = 2000; time = 2.266; dt = 0.001148
ncycle = 3000; time = 3.5; dt = 0.001388
ncycle = 4000; time = 4.818; dt = 0.001386
 Adjusting dt for endtime: t = 5; dt = 0.001418; endtime = 5; new dt = 0.000431
Target reached, total number of steps = 4130
That took 30.45 seconds; total number of steps = 4130; cycles/s = 135.6; cells/s = 1.356e+06
```

   The high pressure region expands and reflects off the grid
   boundaries, which behave like solid walls. Multiple shocks and
   rarefactions are created as the simulation evolves. Due to the
   numerical viscosity inherent in the code the flow will eventually
   damp, if run for long enough.

<!-- ![Animated gif of SOD 2D pressure evolution](sod_2d_pre.gif) -->
![SOD 2D pressure evolution](sod_2d_pre_0054.png)

5. Create an animated gif from the .png files using [imagemajick's](https://www.imagemagick.org/script/index.php) convert:

```
convert -delay 0 -loop 0 sod_2d_pre_*.png sod_2d_pre.gif
```

   Create an mp4 movie file from the .png files using ffmpeg:

```
ffmpeg -r 25 -i sod_2d_pre_%04d.png -vcodec h264 -y -pix_fmt yuv420p sod_2d_pre.mp4
```

<!-- [comment]: # (<video src="sod_2d_pre.mp4" -->
<!-- poster="sod_2d_pre_0000.png" width="604" height="568" controls -->
<!-- preload></video>) -->


<!-- [comment]: # ([youtube link:](https://youtu.be/lZtHi5yg_a4)) -->


<!-- [comment]: # -->
<!-- ([![Alt text](https://img.youtube.com/vi/lZtHi5yg_a4/0.jpg)](https://www.youtube.com/watch?v=lZtHi5yg_a4)) -->

<!-- Youtube videos can be embedded with a static frame:
<a href="http://www.youtube.com/watch?feature=player_embedded&v=lZtHi5yg_a4"
target="_blank"><img src="http://img.youtube.com/vi/lZtHi5yg_a4/0.jpg"
alt="SOD 2D video" width="240" height="180" border="0" /></a> -->

A video of the interaction is available on [youtube](https://www.youtube.com/watch?v=lZtHi5yg_a4).


***


### 2D Colliding Winds Binary

This is a step-by-step introduction to run the 2D colliding winds
binary (CWB) test problem with Arwen. For simplicity, the GNU C++ compiler (default) is used. If you want to use another compiler, see [Configuring](Configuring).

1. Move into the Arwen code directory.

```
> cd arwenSimplePLMDE
```

2. Edit the code so that the variables/parameters have the values
   indicated. The grid has axisymmetry so the calculation is
   cylindrically symmetric. Two identical winds are introduced which
   collide and produce a wind collision region (WCR) which is high
   pressured. The gas in the WCR flows away from the line of centres.
   All grid boundaries allow outflow except the r=0 boundary. The grid contains 200x200 cells over a size
   z=[-1.0e12,1.0e12] cm, r=[0.0,2.0e12] cm.
   
   In constants.h:

```
#define NDIM 2                // First, define the number of dimensions

const int imax = 200;         // number of zones in 1st direction
const int jmax = 200;         // number of zones in 2nd direction
```

   In setup() in setup.cpp:

```
  problem = "CWB";

  // 2D ZRP
  lg.geom = "ZRP";
  lg.ngeomx = 0;
  lg.ngeomy = 1;
  lg.ngeomz = 3;
  
  lg.nleftx = 1; 
  lg.nlefty = 0;
  lg.nleftz = 0;

  lg.nrightx = 1;
  lg.nrighty = 1;
  lg.nrightz = 0;
  
  lg.xmin = -1.0e12;
  lg.xmax = 1.0e12;
  lg.ymin = 0.0;
  lg.ymax = 2.0e12;
  lg.zmin = 0.0;
  lg.zmax = 1.0;

  ncycshow = 1000;
  ncycend = 1e9;
  nprin1d = 1e9;
  nprin2d = 1e9;
  nprin3d = 1e9;
  endtime = 2.0e4;
  tprin1d = 1.0e99;
  tprin2d = 2.0e2;
  tprin3d = 1.0e99;
```

   In setupCWB() in setup.cpp:

```
  tmin = 1.0e4;
  tmax = 1.0e9;

  stars[0].mdot = 1.0e-6*msol/yr;
  stars[0].vinf = 2.0e8;
  stars[0].xpos = -5.0e11;
  stars[0].ypos = 0.0;
  stars[0].zpos = 0.0;

  stars[1].mdot = 1.0e-6*msol/yr;
  stars[1].vinf = 2.0e8;
  stars[1].xpos = 5.0e11;
  stars[1].ypos = 0.0;
  stars[1].zpos = 0.0;

  tamb = 1.0e4;         // K
  avgmassamb = 1.0e-24; // g
  remapi = 10;
  ```

   In star.h:

```
const int nstars = 2;
```

3. Compile and run the code:

```
> make clean
> make
> ./arwen 
Initial time = 0; dt = 12.41; endtime = 2e+04
ncycle = 1000; time = 9418; dt = 9.483
ncycle = 2000; time = 1.976e+04; dt = 10.78
 Adjusting dt for endtime: t = 1.999e+04; dt = 10.78; endtime = 2e+04; new dt = 6.164
Target reached, total number of steps = 2023
That took 75.58 seconds; total number of steps = 2023; cycles/s = 26.77; cells/s = 1.071e+06
```

   The following density structure is obtained.

![CWB 2D density image](cwb_2d_rho_0100.png)

   Create an .mp4 file of the evolution:

```
ffmpeg -r 25 -i cwb_2d_rho_%04d.png -vcodec h264 -y -pix_fmt yuv420p cwb_2d_rho.mp4
```
