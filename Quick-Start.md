### Download the Code

You can download the latest public version on the [Github repository](https://github.com/jmpittard/arwenSimplePLMDE). You can download the code from the repository using any Git client. To download the code using the standard git clone, type:

```
> git clone https://github.com/PrincetonUniversity/athena-public-version
```

To retrieve the latest update, move into the code directory and type:

```
> git pull
```

For more information, please consult the documentation of the Git client you use.

### Configuring and compiling

arwenSimplePLMDE is compiled using the Makefile. Edit the Makefile as necessary (to set the c++ compiler, plus any header and library files you wish to use). From the top-level directory, the code can be compiled as follows:

```
> make clean
> make
```

This places the executable ```arwen``` in the top level directory. 

### Running

The code is easily run by typing the name of the executable:

```
> ./arwen
```