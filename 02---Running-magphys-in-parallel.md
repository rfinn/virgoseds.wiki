# Creating magphys input from John's photometry file

```
legacy2magphys.py
```

Going to run magphys on 3 different versions of the files:
- no extinction correction
- legacy extinction correction
- salim extinction correction (mainly differs in treatment of galex fluxes)



# setting up files
The data files are in 

```
/home/siena.edu/rfinn/research/Virgo/magphysParallel
```
This includes the filter files and the files with photometry:
* legacyFiltersN.dat
* legacyFiltersS.dat
* magphysInputN.dat
* magphysInputN.dat

To set up the files for each individual galaxy:
```
cd ~/research/Virgo/magphysParallel
source $magphys/.magphys_bashrc
python ~/github/virgoseds/python/setupLegacyParallel.py 
```

There should now be an output directory with a subfolder for each galaxy.

# scripts for using slurm's array option

then create the bash file to submit

```
cd output
python ~/github/virgoseds/python/make_sbatch_array_files.py 

```

You can check on the process of the jobs using 

```
squeue
```

And  cancel the job if needed using

```
scancel
```


