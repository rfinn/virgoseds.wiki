# Notes
* running again 2024-Mar-24 after 
  * adding a floor the the photometric errors of 2% in g,r,z and 5% in [FUV,NUV,W1-W4].
  * fixing an indexing issue with extinction corrections
* running again 2024-Apr-24 after
  * increasing floor in photometric errors to 10% in g,r,z and 13% in galex and wise
  * also had an indexing error when parsing the percentile lines, so that I was calling the median plus 1 sigma


# Commit code and pull on grawp

- Commit code on laptop
- pull code on grawp

```
cd ~/github/virgoseds
git pull
```

# Creating magphys input from John's photometry file

After a bunch of testing that is documented in [this notebook](https://github.com/rfinn/virgoseds/blob/main/notebooks/creating-magphys-input-files.ipynb), we settled on using the fluxes in Aperture 06 as input for magphys.  We are not applying a correction to scale these to a total flux - we will do that post magphys, once we decide on the best approach.

- We are going to run magphys on 4 different versions of the files:
  - no extinction correction
  - no extinction correction, and no z-band data, to see if offset b/w N and S gets better
  - legacy extinction correction
  - salim extinction correction (mainly differs in treatment of galex fluxes)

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
- The photometry files are created on the laptop, so they should be copied to grawp

```
cd ~/research/Virgo/legacy-phot
scp magphysInput*.dat grawp:research/Virgo/magphysParallel/.
```


- The filter files, including a version with the z-band fit option set to zero, are on the laptop. (The filter files are also created by legacy2magphys.py as well, but something might not be working with this anymore).
- These can be copied to grawp:

```
scp legacyFilters*.dat grawp:research/Virgo/magphysParallel/.
```

- The data files that we will feed into magphys are now on grawp in 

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


The photometry files that we copied over from the laptop contain the data for all the galaxies in one file.  To run magphys in parallel, we will create a directory for each galaxy, and the directory will contain *observations.dat* and *filters.dat* files that contain the photometry and filter info for each galaxy.


To set up the files for each individual galaxy, we first need to load the python module on grawp:

```
module load Python3
```
Then move to magphys directory
TODO: move output to `/mnt/astrophysics/rfinn` so I can access it from draco.

```
cd ~/research/Virgo/magphysParallel
source $magphys/.magphys_bashrc
```
We will then use this program to set up the individual directories:
```
python ~/github/virgoseds/python/setupLegacyParallel.py --help

usage: make_sbatch_array_files.py [-h] [--ext EXT] [--nozband] [--nogalex] [--submit]

Program to create bash script to run magphys in parallel. This uses the array option in slurm so that the processes are associated
with the same process id, rather than submitting a bunch of individual jobs. The script can be submitted by setting the --submit
flag.

optional arguments:
  -h, --help  show this help message and exit
  --ext EXT   extinction correction to apply. 0=None; 1=Legacy Survey; 2=Salim/Leroy. Default is zero. The main difference between
              1 and 2 is how the GALEX fluxes are handled. See Leroy+2019 and Salim+2016 for more details.
  --nozband   do not use z-band in sed fits. Default is false. usually you will not adjust this. adding option for testing to see
              if this is the root of the systematic difference in magphys results between N and S samples.
  --nogalex   do not use galex data. Default is false. If this is set, the galex errors will be set to very large values so that
              they will not affect the fit but they will be passed through for comparison with the best-fit model.
  --submit    Set this option to submit the script to slurm. Default is false. You can check output JOB_{scriptid}.sh. If
              everything looks good, then add submit flag.

```

### Setting up no extinction correction, using z-band

```
python ~/github/virgoseds/python/setupLegacyParallel.py 
```

This takes a minute or so to complete.  When finished, there should be an **output** directory with a subfolder for each galaxy.


### Setting up no extinction correction, don't use z-band

```
python ~/github/virgoseds/python/setupLegacyParallel.py --nozband
```

When finished (40ish seconds), there should now be an **output-nozband** directory with a subfolder for each galaxy.


### Setting up legacy extinction correction, no z-band

```
python ~/github/virgoseds/python/setupLegacyParallel.py --ext 1 --nozband
```

There should now be an **output-nozband-legacyExt** directory with a subfolder for each galaxy.

A comparison of the results with and without the z-band show that the systematic offset between N and S (when compared to z0MGS stellar masses) disappears when the z-band data is not used.  Therefore, we are going to have our first set of stellar masses that will be calculated without the z band.

### Setting up S16 extinction correction, no z-band

```
python ~/github/virgoseds/python/setupLegacyParallel.py --ext 2 --nozband
```

There should now be an **output-nozband-salimExt** directory with a subfolder for each galaxy.


### Legacy extinction, no galex

```
python ~/github/virgoseds/python/setupLegacyParallel.py --ext 1 --nozband --nogalex
```

```
python ~/github/virgoseds/python/setupLegacyParallel.py --ext 1  --nogalex

```

# Run magphys using scripts that employ slurm's array option

```
cd ~/research/Virgo/magphysParallel
source $magphys/.magphys_bashrc
```

then create the bash file to submit

```

python ~/github/virgoseds/python/make_sbatch_array_files.py --help


usage: make_sbatch_array_files.py [-h] [--ext EXT] [--nozband] [--submit]

Program to create bash script to run magphys in parallel. This uses the array
option in slurm so that the processes are associated with the same process id,
rather than submitting a bunch of individual jobs. The script can be submitted
by setting the --submit flag.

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
  --submit    Set this option to submit the script to slurm. Default is false.
              You can check output JOB_{scriptid}.sh. If everything looks
              good, then add submit flag.
```

So to run for the default configuration of no extinction correction, but using the zband data:
```
cd  ~/research/Virgo/magphysParallel/output
python ~/github/virgoseds/python/make_sbatch_array_files.py 
```

check the output script.  If it looks ok

```
python ~/github/virgoseds/python/make_sbatch_array_files.py --submit
```
You can check on the process of the jobs using 

```
squeue
```

And  cancel the job if needed using

```
scancel
```


## To run magphys on the 3 additional variations

I'm not if I should submit all of these jobs at once, or if I should let the first set complete before launching the second.  I think I will try launching the no extinction run simultaneously, and we can see what happens.  One set takes just under 4 hrs to complete.  

Tried launching the second one and got the error:

```
rfinn@grawp:~/research/Virgo/magphysParallel/output-nozband> python ~/github/virgoseds/python/make_sbatch_array_files.py --nozband --submit
Submitting job to process Dirs.txt

sbatch: error: Slurm temporarily unable to accept job, sleeping and retrying
sbatch: error: Batch job submission failed: Resource temporarily unavailable

```
Perhaps there is a limit to the number of jobs I can submit, or the first job is utilizing all the resources.  I will have to wait to submit the second one.  (note to self- should be finished by 7 pm)
### No Extinction Correction, no zband data
```
cd  ~/research/Virgo/magphysParallel/output-nozband
python ~/github/virgoseds/python/make_sbatch_array_files.py --nozband --submit
```

### Legacy Extinction Correction without zband data
```
cd  ~/research/Virgo/magphysParallel/output-nozband-legacyExt
python ~/github/virgoseds/python/make_sbatch_array_files.py --nozband --ext 1 --submit
```

### S16 Extinction Correction without zband data
```
cd  ~/research/Virgo/magphysParallel/output-nozband-salimExt
python ~/github/virgoseds/python/make_sbatch_array_files.py --nozband --ext 2 --submit
```

# Running JM's v3 catalog
Created new input catalogs on linux laptop and copied them to grawp according to the directions above.

## Setting up directories
On grawp:
```
cd research/Virgo/magphysParallel/
python ~/github/virgoseds/python/setupLegacyParallel.py
python ~/github/virgoseds/python/setupLegacyParallel.py --ext 1
python ~/github/virgoseds/python/setupLegacyParallel.py --ext 2
source $magphys/.magphys_bashrc
```
## No Extinction Correction

```
cd output
python ~/github/virgoseds/python/make_sbatch_array_files.py 
less JOB_VFIDall.sh 
less Dirs.txt 
python ~/github/virgoseds/python/make_sbatch_array_files.py --submit
squeue
```
started at 15:08 pm; finished by 19:50 pm


## Legacy Extinction
```
cd /home/siena.edu/rfinn/research/Virgo/magphysParallel/output-legacyExt/
python ~/github/virgoseds/python/make_sbatch_array_files.py --ext 1 --submit

```

## Legacy Extinction with no z-band

In Jan 2024, I am running JM's v3 catalog again, but w/out the z-band photometry.
This is the one that we will use moving forward b/c there is apparently a problem with the z-band photometry in the dr9 data, where a new sky subtraction method is overestimating the sky and removing some of the outer flux in large, extended galaxies.

```
cd /home/siena.edu/rfinn/research/Virgo/magphysParallel/output-nozband-legacyExt/
python ~/github/virgoseds/python/make_sbatch_array_files.py --ext 1 --nozband --submit
```

Started job running on 26-Jan-2024 at 11:21 EST.

# Plotting Results
I have code to plot the pdfs for each galaxy.  I decided to separate this from the part that is running magphys, but they could probably be merged.

Run this on grawp from the directory that contains a subdirectory for each galaxy.  For example:
```
cd /home/siena.edu/rfinn/research/Virgo/magphysParallel/output-nozband-legacyExt/
python ~/github/virgoseds/python/make_sbatch_array_plotpdfs.py --ext 1 --nozband --submit
```

```
cd /home/siena.edu/rfinn/research/Virgo/magphysParallel/output-legacyExt/
python ~/github/virgoseds/python/make_sbatch_array_plotpdfs.py --ext 1 --submit
```

### Build html index on the virgo vms

I build the index.html pages on grawp.  
```
cd /mnt/qnap_home/rfinn/research/Virgo/magphysParallel/
cd output-legacyExt/
python ~/github/virgoseds/python/build_magphys_index.py 
cd ../output-nozband-legacyExt/
python ~/github/virgoseds/python/build_magphys_index.py 
cd ..
```
I transfer the files from `draco`, 
```
cd /mnt/qnap_home/rfinn/research/Virgo/magphysParallel
```

Then use `rsync` to sync the files to fitsxfr.siena.edu
```
rsync -avz --exclude="*.lbr" --exclude="job.out.*" output-legacyExt fitsxfr.siena.edu:/var/www/html/fits/magphys/.
rsync -avz --exclude="*.lbr" --exclude="job.out.*" output-nozband-legacyExt fitsxfr.siena.edu:/var/www/html/fits/magphys/.
```
