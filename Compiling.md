### Makefile

Before building the code, and after each time the code is edited,
object (.o) files created during previous builds should be removed:

```
> make clean
```

Then build the code with:

```
> make
```

This process creates the executable file ```arwen```.

### Compatability

Because Arwen is written in standard C++ (although most of it is
simpler C code), it should be compiled using any compiler supporting
the standard. This includes the GNU C++ compiler (g++), the Intel C++
compiler (icc/icpc), Clang, etc.

### For best performance

Builds should be made with ```-O3``` optimization.
On Intel-based systems it is strongly recommended that the Intel C++
Compiler suite (icc, version 15 or later) is used since it creates a
significantly faster executable compared to other compilers. More
aggressive optimization can be tried by adding the ```-fast``` option
to ```CFLAGS```. 

