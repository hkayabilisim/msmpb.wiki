The program *msmpb* is the C implementation of periodic multi-level summation algorithm provided in: [Multilevel summation for periodic electrostatics using B-splines](https://doi.org/10.1063/5.0040925)
The Journal of Chemical Physics vol. 154 issue 14 (2021) pp: 144105

It has the option of using Fast Fourier Transform (FFT) for the long-range interactions (at the top-level). To use this feature, first, install [fftw3](http://www.fftw.org) and compile with *-lfftw3*, otherwise, with *-DNOFFT*. If you would like to integrate our implementation into your program, please take a look at the [Driver](https://github.com/hkayabilisim/msmpb/wiki/Driver) and [Interface](https://github.com/hkayabilisim/msmpb/wiki/Interface) pages. 

Quick Start
-----------
If everything goes smoothly, you should be able to fetch the repository and compile as follows:
```
$ git clone https://github.com/hkayabilisim/msmpb.git
$ cd msmpb/code
$ make
$ make demo
```

Sanity Checks
-------------
Let's calculate the Madelung Constant of NaCl crystal by using our implementation.

```
$ cd msmpb/code
$ ./msmpb ../data/NaClN8 --a0 6 -M 8 --nu 8 | grep '"utotal"'
"utotal" : -6.9902476878459758e+00,
```
Dividing the total potential energy (*utotal*) by four (since there are eight atoms in our particle configuration) we get *-utotal/4 = -1.747561921961494* which matches to the Madelung constant (based on two-ions) published in [here](https://chem.libretexts.org/Bookshelves/Inorganic_Chemistry/Map%3A_Inorganic_Chemistry_(Housecroft)/06%3A_Structures_and_energetics_of_metallic_and_ionic_solids/6.13%3A_Lattice_Energy_-_Estimates_from_an_Electrostatic_Model/6.13E%3A_Madelung_Constants).

Similarly, we can use 64-atom version of NaCl stored in data/NaClN64. 
```
$ ./msmpb ../data/NaClN64 --a0 64 -M 8 --nu 10 | grep '"utotal"'
"utotal" : -5.5922067027770595e+01,
```
Again if we we divide *-utotal/32 = 0.17475645946178311*, it matches to the constants published [here](https://chem.libretexts.org/Bookshelves/Inorganic_Chemistry/Map%3A_Inorganic_Chemistry_(Housecroft)/06%3A_Structures_and_energetics_of_metallic_and_ionic_solids/6.13%3A_Lattice_Energy_-_Estimates_from_an_Electrostatic_Model/6.13E%3A_Madelung_Constants) and [here](https://www2.cpfs.mpg.de/~kasinath/pqm/lecturenotes/lecture10/Kittel_Madelung_potential.pdf).







