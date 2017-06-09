### 1D Sod Shock Tube

This is a step-by-step introduction to run the 1D Sod shock tube test problem with Arwen. For simplicity, the GNU C++ compiler (default) is used. If you want to use another compiler, see [Configuring](Configuring).

1. Move into the Arwen code directory.

```
> cd arwenSimplePLMDE
> pwd
/home/(yourname)/arwenSimplePLMDE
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

The code will print information about each time step, and finish with diagnostic information like zone-cycles/second.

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






