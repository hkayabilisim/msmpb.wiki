Assuming that you've successfully [compiled](https://github.com/hkayabilisim/msmpb/wiki/Compiling) the drivers, you can use the Python wrapper ([msmpb_wrapper](https://github.com/hkayabilisim/msmpb/blob/master/code/msmpb_wrapper.py)) to communicate with MSM and PME [drivers](https://github.com/hkayabilisim/msmpb/wiki/Driver) as follows.


```python
from msmpb_wrapper import *

data = {'name':'spceN300' ,'N':300  ,'A':20}

msm = runMSM(data, M=75, a0=4, nu=6, L=1)
pme = runPME(data, M=75, a0=4, nu=6)

print("Number of atoms %d " % msm['N'])
print("Energy (MSM) %f " % msm['utotal'])
print("Energy (PME) %f " % pme['utotal'])
```

```Bash
$ python3 msmpb_wrapper_demo.py 
Number of atoms 300 
Energy (MSM) -64.697519 
Energy (PME) -64.358623 
```

For more examples, you can check the Python scripts under code/journal folder.

