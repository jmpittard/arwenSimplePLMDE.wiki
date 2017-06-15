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

The high pressure region expands and reflects off the grid boundaries,
which behave like solid walls. Multiple shocks and rarefactions are
created as the simulation evolves. Due to the numerical viscosity
inherent in the code the flow will eventually damp, if run for long enough.

5. Create an animated gif from the .png files using [imagemajick's](https://www.imagemagick.org/script/index.php) convert:

```
convert -delay 0 -loop 0 sod_2d_pre_*.png sod_2d_pre.gif
```

![Animated gif of SOD 2D pressure evolution](sod_2d_pre.gif)

Create an mp4 movie file from the .png files using ffmpeg:

```
ffmpeg -r 25 -i sod_2d_pre_%04d.png -vcodec h264 -y -pix_fmt yuv420p sod_2d_pre.mp4
```

<video src="sod_2d_pre.mp4" poster="sod_2d_pre_0000.png" width="604" height="568" controls preload></video>

[youtube link:](https://youtu.be/lZtHi5yg_a4)

[![Alt text](https://img.youtube.com/vi/lZtHi5yg_a4/0.jpg)](https://www.youtube.com/watch?v=lZtHi5yg_a4)

### 2D Colliding Winds Binary

![CWB 2D density image](cwb_2d_rho_0010.png)
