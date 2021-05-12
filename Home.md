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
### NaCl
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

### CsCl
Similar to NaCl, Madelung constant for CsCl can be found

```
$ ./msmpb ../data/CsClN2 --a0 64   --nu 10   | grep '"utotal"'
"utotal" : -2.0353615082744909e+00,
```
Since there are already two ions in CsClN2 data, *utotal* is the Madelung constant as it agrees with the published value [here (page 745)](https://www.researchgate.net/journal/Journal-of-Mathematical-Chemistry-1572-8897/publication/284219270_Computation_of_the_Madelung_constant_for_hypercubic_crystal_structures_in_any_dimension/links/5fbe930c92851c933f5c29aa/Computation-of-the-Madelung-constant-for-hypercubic-crystal-structures-in-any-dimension.pdf?_sg%5B0%5D=0bVvCczEEai6qiFCPYDw_6I0x5pX3oIBcr0TIHrwiAiOuKnu-VpT0EfuLQbcNG34YP25sNjKV3Pz-9z2FAFUoA.mOhH5xItNjJJwdM9VecXPpV8yfxG4WjiWLFfiOtueMb50fRD_G12yk22X3emo2pmHKTaHNiBQeNpu26az2BUmA&_sg%5B1%5D=ipqEz_CNkHZPsP3BqfBZRJ0_Qd2GVXutin-BXqfu6eo08PtFN26t5FCWgcf8ENiME3uFEy2Q0q6ghzSKckedGM9k6YepCrISWHlhXQmGRDs7.mOhH5xItNjJJwdM9VecXPpV8yfxG4WjiWLFfiOtueMb50fRD_G12yk22X3emo2pmHKTaHNiBQeNpu26az2BUmA&_iepl=) 

### Astrophysics simulation data
Finally, let's use astrophysical simulation data provided in data/changaN30000 which is the customized version of [lambs.00200_subsamp_30K ](https://github.com/N-BodyShop/tests/blob/master/forces/lambs.00200_subsamp_30K) used in [ChaNGa](https://github.com/N-BodyShop/changa) simulation software. First run msmpb and check the first couple of calculated forces in msmpb.acc.

```
$ ./msmpb ../data/changaN30000 --a0 0.1 
$ head -5 msmpb.acc 
30000
-8.1557529657209873      
-0.6384774132223694      
0.1918406388318572       
0.4300412437354701       
```

For the sake of simplicity let's compare the first three force components published in [direct.acc](https://raw.githubusercontent.com/N-BodyShop/tests/master/forces/periodic/direct.acc). For more information about the structure of *.acc files, please check [Dataset](https://github.com/hkayabilisim/msmpb/wiki/Dataset).

| MSM force               | [Direct force](https://raw.githubusercontent.com/N-BodyShop/tests/master/forces/periodic/direct.acc) | 
| ----------------------- |:-------------:| 
| -8.1557529657209873     | -8.1557925716460247  | 
| -0.6384774132223694     | -0.63849000644412335 |  
| 0.1918406388318572      | 0.19183805444542171  |   



