# Installing on Siena's HPC

# setting up files

# Launch sequence

```
cd ~/research/Virgo/magphysParallel
source $magphys/.magphys_bashrc
python ~/github/virgoseds/python/setupLegacyParallel.py 
```

then create the bash file to submit

```
cd output
python ~/github/virgoseds/python/make_sbatch_array_files.py 

```



# scripts for using slurm's array option

