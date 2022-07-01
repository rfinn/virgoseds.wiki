# Commit code and pull on grawp

- Commit code on laptop
- pull code on grawp

```
cd ~/github/virgoseds
git pull
```

# Creating magphys input from John's photometry file

- Going to run magphys on 4 different versions of the files:
  - no extinction correction
  - legacy extinction correction
  - salim extinction correction (mainly differs in treatment of galex fluxes)
  - no extinction correction, and no z-band data, to see if offset b/w N and S gets better

- Create all the input files on the laptop, and then copy the files to grawp.

```
python legacy2magphys.py --help

usage: legacy2magphys.py [-h] [--ext EXT]

Program to convert phot files from JM to magphys input

optional arguments:
  -h, --help  show this help message and exit
  --ext EXT   extinction correction to apply. 0=None; 1=Legacy Survey;
              2=Salim/Leroy. The main difference between 1 and 2 is how the
              GALEX fluxes are handled. See Leroy+2019 and Salim+2016 for more
              details.
```

Create input photometry file for no extinction correction:
```
%run ~/github/virgoseds/python/legacy2magphys.py
```

Create input photometry file for Legacy extinction correction:
```
%run ~/github/virgoseds/python/legacy2magphys.py --ext 1
```

Create input photometry file for Salim extinction correction:
```
%run ~/github/virgoseds/python/legacy2magphys.py --ext 2
```

# Copying photometry and filter files to grawp
- The original files are on the laptop, so they should be copied to grawp

```
cd ~/research/Virgo/legacy-phot
scp magphysInput*.dat grawp:research/Virgo/magphysParallel/.
```

- The filter files are created by legacy2magphys.py as well (although something might not be working with this anymore).
- The files, including a version with the z-band fit option set to zero, are on the laptop.
- These can be copied to grawp:

```
scp legacyFilters*.dat grawp:research/Virgo/magphysParallel/.

```

- The data files that magphys is using are now on grawp in 

```
/home/siena.edu/rfinn/research/Virgo/magphysParallel
```

This includes two options for the filter files
* legacyFiltersN.dat
* legacyFiltersS.dat
* legacyFiltersN-nozband.dat
* legacyFiltersS-nozband.dat

 and three options for the with photometry:

* magphysInputN.dat
* magphysInputN.dat

* magphysInputN_legacyExt.dat
* magphysInputN_legacyExt.dat

* magphysInputN_salimExt.dat
* magphysInputN_salimExt.dat



# Setting up individual files for input into magphys
To set up the files for each individual galaxy:

```
python ~/github/virgoseds/python/setupLegacyParallel.py --help

usage: setupLegacyParallel.py [-h] [--ext EXT] [--nozband]

Program to convert phot files from JM to magphys input

optional arguments:
  -h, --help  show this help message and exit
  --ext EXT   extinction correction to apply. 0=None; 1=Legacy Survey;
              2=Salim/Leroy. Default is zero. The main difference between 1
              and 2 is how the GALEX fluxes are handled. See Leroy+2019 and
              Salim+2016 for more details.
  --nozband   do not use z-band in sed fits. Default is false. usually you
              will not adjust this. adding option for testing to see if this
              is the root of the systematic difference in magphys results
              between N and S samples.

```

### Setting up no extinction correction, using z-band

```
python ~/github/virgoseds/python/setupLegacyParallel.py 

```

There should now be an *output* directory with a subfolder for each galaxy.


### Setting up no extinction correction, don't use z-band

```
python ~/github/virgoseds/python/setupLegacyParallel.py --nozband

```

There should now be an *output-nozband* directory with a subfolder for each galaxy.


### Setting up legacy extinction correction, use z-band

```
python ~/github/virgoseds/python/setupLegacyParallel.py --ext 1

```

There should now be an *output-legacyExt* directory with a subfolder for each galaxy.

### Setting up S16 extinction correction, use z-band

```
python ~/github/virgoseds/python/setupLegacyParallel.py --ext 2

```

There should now be an *output-salimExt* directory with a subfolder for each galaxy.


# Run magphys using scripts that employ slurm's array option

```
cd ~/research/Virgo/magphysParallel
source $magphys/.magphys_bashrc
```

then create the bash file to submit

```

python ~/github/virgoseds/python/make_sbatch_array_files.py --help

usage: make_sbatch_array_files.py [-h] [--ext EXT] [--nozband NOZBAND]

Program to get maphys running

optional arguments:
  -h, --help         show this help message and exit
  --ext EXT          extinction correction to apply. 0=None; 1=Legacy Survey;
                     2=Salim/Leroy. The main difference between 1 and 2 is how
                     the GALEX fluxes are handled. See Leroy+2019 and
                     Salim+2016 for more details.
  --nozband NOZBAND  use z-band in sed fits. usually you will not adjust this.
                     adding option for testing to see if this is the root of
                     the systematic difference in magphys results between N
                     and S samples.

```

You can check on the process of the jobs using 

```
squeue
```

And  cancel the job if needed using

```
scancel
```


To run magphys on the 3 additional variations,
```

python ~/github/virgoseds/python/make_sbatch_array_files.py 

```

