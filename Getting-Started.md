To quickly start using the model you need two things: (1) the [base code](https://github.com/OSU-CEOAS-Schmittner/UVic2.9) and (2) a local run directory. Click on the base code link to download it. You also need the following installed on your system: perl, a fortran compiler, a C preproessor, and a netcdf library.

Make sure the mk script is in your paths settings. I have it in /usr/local/models/UVic_ESCM and in my .bashrc I have this line included: `export PATH=$PATH:/usr/local/models/UVic_ESCM`. This way, when you type `mk` from any directory you should get a description of the `mk` utility, which is similar to `make`. `mk` is written in `perl`, so you need `perl` installed on your system. You also need a fortran compiler installed on your system.

You may also need to modify the `mk.ver` file, which is in the `run` directory of the base code. This file contains the compiler commands. In my case, I use the intel compiler (ifort), the relevant block looks like this:
```
#set defaults for any UNSET variables that may be OSTYPE or HOST dependent
Option_Prefix_Default = -D
#Preprocessor_Default = /lib/cpp -traditional -P -C
Preprocessor_Default = /lib/cpp -P
Module_Extension_Default = mod
Run_File_Default = run/run
Libraries_Default = -lnetcdf
Libraries_Directory_Default = lib_linux
Libraries_Directory_Prefix_Default = -L
Compiler_Default_F = ifort -r8 -O3 -warn nouncalled -c
Compiler_Default_f = ifort -r8 -O3 -warn nouncalled -c
Compiler_Default_F90 = ifort -r8 -O3 -warn nouncalled -FR -c
Compiler_Default_f90 = ifort -r8 -O3 -warn nouncalled -FR -c
Linker_Default = ifort -r8 -O3 -warn nouncalled -o
```
`cpp` is the C preprocessor, which is used to create different versions of code using options, which are listed in the `mk.in` file. You notice that the netcdf library is used, which must be installed.

Next create your local directory. Examples are available [here (physics only)](https://github.com/OSU-CEOAS-Schmittner/UVic2.9-local) and [here (with BGC)](https://github.com/andreasschmittner/UVicMOBI_fct_npzd_o2_n_fe_ca_caco3_sed). Theoretically you may only need an mk.in file to start with. But while this may work it would create a model that may be untested. If you want to reproduce previous results you also need the same input data files, which are in the /data directory, and the control.in file, which contains parameters that are read at runtime. So, the bare minimum you typically need to start a new run is the mk.in and control.in files and the data directory.

Now edit the mk.in file. Near the top you need to change the *Version_Directory*, which is the path to the base code on your local machine. In my case the base code is at `/home/aschmitt/models/UVic2.9/git_test/myfork/UVic2.9`, so the first line in the mk.in file looks like this:

`Version_Directory = /home/aschmitt/models/UVic2.9/git_test/myfork/UVic2.9`

Now you should be able to compile by going to your local run directory and typing
`mk e`. The compilation proceeds in two steps: 
1. evaluating the mk.in file the C pre-processor creates the /code subdirectory
2. the fortran compiler uses that code to create the executable usually called `UVic_ESCM`.
If anything goes wrong during the compilation look in the `mk.log` file for error messages. Fix the errors are recompile using `mk e`.

If the compilation was successful you'll see the executable appear.

Before you run the model you may want to edit the `control.in` file to specify things like run time (`runlen`) and output frequency (`tsiint` and `timavgint`). The averaging time of the output files is set by `tsiper` and `timavgper`. Other more frequently updated parameters in `control.in` are `init` (use _true_ if you want to start from scratch and _false_ if you restart from a previous run), `restrt` (use _true_ if you want to write a restart file at the end of your run) and `restint`, which specifies the frequency of restart files output.

To run you could simply type `UVic_ESCM > pr` on the command line or if you work on a cluster like me you may need a script that submits a job to the queue. 

Once the executable is running you'll get output written into the `pr` file and after a while you should also see results in the `tsi` and `tavg` files accumulating. You can check the progress by typing `tail pr` to look at the end of the `pr` file.



