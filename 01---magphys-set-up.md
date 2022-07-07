# Essential References
* [magphys readme](http://www.iap.fr/magphys/ewExternalFiles/readme.pdf)
* we are making use of WISE photometry, so the appropriate reference is [da Cunha, Charlot & Elbaz (2008, MNRAS 388, 1595).](https://ui.adsabs.harvard.edu/abs/2008MNRAS.388.1595D/abstract)

# Installing Code
* Using original, with BC03 stellar libraries
* downloaded code from [here](https://www.dropbox.com/s/ld73iy1vhpn0wtr/magphys.tar.gz?dl=0)
* unpacked into ~/software/magphysBC03

# Environment Variables
* the fortran programs and shell scripts depend on several environment variables.
* the scripts that come with the software (the 07 stellar libraries) are written in tcsh.
* I adapted them to bash.


* You need to first define the environment variable magphys to point to the software directory.  I added the following line in my .bashrc file
```
export magphys="/home/rfinn/software/magphysBC03"
```

* the .magphys_bashrc sets the remaining variables (add once file is uploaded)

```

```

# Updated Filter Files

* we are running magphys on photometry from the Legacy Survey.  The filters for the northern region were not in magphys, so we requested that these be added (add FILTER.RES and filters.log to repository).
* [list of filters](https://github.com/rfinn/virgoseds/tree/main/filters)

| Filter |FUV| NUV| g| r| z| W1| W2| W3| W4|
|--------|---|----|--|--|--|---|---|---|---|
| North | 123 | 124 |551 | 552 |553 |280 |281 |282 |414  |
| South | 123 | 124 |426 | 427|429 |280 |281 |282 |414  |

# Compiling
* the Makefile has all the compile details set up.
* if recompiling, remove *.o
* then
```
make all
```

# Building Libraries

* Our sample spans a very limited redshift range (-800 km/s, 3300 km/s).
* In terms of redshift, this is [-0.00249833,  0.010999  ]
* If we make a grid with dz=0.0001, then we would need 135 libraries.
* This is MUCH fewer and therefore this would be much faster than creating a library for each galaxy individually.
* Computationally, this takes a while.  Therefore, this would be good to run in parallel, with each instance creating a library for one redshift step.
* This could be a nice task for the array option in slurm.
* QUESTION: should we use Vcosmic, and not vr?  We want distances?  or do we need the observed redshift to get the correct flux through the filter?  But then the absolute values of mstar and sfr will almost surely be wrong.
* DECIDED NOT TO DO THIS BECAUSE IT'S MORE WORK RIGHT NOW, AND THE FULL SAMPLE TAKES <4 HRS TO RUN.