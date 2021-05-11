There are three sample drivers available:

* Simple driver: [example.c](https://github.com/hkayabilisim/msmpb/blob/master/code/example.c)
* Advanced driver: [msmpb.c](https://github.com/hkayabilisim/msmpb/blob/master/code/msmpb.c)
* PME driver: [pme.c](https://github.com/hkayabilisim/msmpb/blob/master/code/pme.c)

Simple driver
-------------
[example.c](https://github.com/hkayabilisim/msmpb/blob/master/code/example.c) contains the minimum requirements to run our MSM implementation on a sample water configuration [h2o.dat](https://github.com/hkayabilisim/msmpb/blob/master/code/h2o.dat) located in the same folder.  It does not have a parameter; you just compile and run. If you would like to change an interface parameter such as cutoff or number of grid points, you should edit the driver and recompile.
```
$ ./example 
error estimate = 0.001000
number of levels = 1
short-range cutoff = 4.000000
order of accuracy = 10
using FFT = true
top level grid is 75 x 75 x 75
number of grid levels = 1
energy = -14286.761537
```

Advanced driver
---------------
[msmpb.c](https://github.com/hkayabilisim/msmpb/blob/master/code/msmpb.c) is more like a wrapper providing a command-line interface to modify the parameters and select different particle configurations. When it is run without a command-line parameter, it returns its usage.

```
$ make
$ ./msmpb
Usage: msmpb dataFile [--a0 cutoff] [--nu accuracyOrder] [-M grid-spacing] 
[-L numberOfLevels] [--perturb]
[--repl replx reply replz]
[--edge a11 a12 a13 a21 a22 a23 a31 a32 a33]
[--bincoor file]
[--potfile .pot file]
[--accfile .acc file]
```
Only the dataFile parameter is mandatory. Assuming that you are under "code" folder, you define the name of the data without extension as follows:
```
$ ls ../data/Box44*
../data/Box44.acc ../data/Box44.ini ../data/Box44.pot
$ ./msmpb ../data/Box44
{
"time_partcl2partcl" : 0.00754700,
"time_nlist" : 0.10820400,
...
"poterror" :    2.4752861018128633e-01,
"potabserror" :     3423.8176913878269261
}
```
For the definition of data files and the explanation of the extensions ini/acc/pot please read [Dataset](https://github.com/hkayabilisim/msmpb/wiki/Dataset) page. The msmpb driver produces a JSON output so that the output can be parsed easily especially when working with Python scripts. To obtain the same potential energy with the simple driver example, let's provide the same interface parameters on the command-line and filter the output. 
```
$ ./msmpb ../data/Box44 --a0 4 --nu 10 -M 75 -L 1 | grep utotal
"utotal" : -1.4286761536705160e+04,
```

In addition to the standard output, the program also creates two output files: msmpb.pot and msmpb.acc under the folder where you run the program. As you may guess, the first one is total potential energy calculated by the program whereas the second contains the accelerations. In the following example, as soon as the program is run on Box44, the two files emerged. If you look at the contents of these files and compare them with Box44.acc and Box44.pot files, you should see similar values. In fact, the program itself does an internal check to see how close it determined the potential energy and forces. In the following example, I filtered the relative force and potential energy errors:

```bash
$ ./msmpb ../data/Box44 --a0 6 --nu 8 | grep -E 'deltaF/Fref|poterror'
"deltaF/Fref" :    2.9531203099908236e-04,
"poterror" :    5.5063843585152381e-04,
```

There are two automatically generated files:
```
$ ls msmpb.pot msmpb.acc 
msmpb.acc msmpb.pot
```
These two files are expected to be very close to the reference potential (*.pot) and acceleration values (*.acc) stored under the data folder.

```
$ head -5 ../data/Box44.acc      [--> reference]
65850
-0.2939820164984329      
-0.4038180213060187      
-0.2472800620784009      
-0.0942437573088348      
$ head -5 msmpb.acc              [--> calculated]
65850
-0.2939583177220130      
-0.4038268946890992      
-0.2472764192575887      
-0.0942555882271368      


$ cat ../data/Box44.pot          [--> reference]
  -1.3832007899532393e+04
$ cat msmpb.pot                  [--> calculated]
  -1.3839624334726877e+04
```


