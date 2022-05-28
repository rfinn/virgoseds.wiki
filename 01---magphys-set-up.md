# References to Read Before Starting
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

# Testing Code

# Issues