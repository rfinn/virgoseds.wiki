# rsync results from grawp to linux laptop

On laptop
```
cd research/Virgo/magphys/magphysParallelGrawp/
mkdir output-"variation" # e.g. legacy-extinction
cd output-legacy-extinction
rsync -av --exclude '*.lbr' grawp:research/Virgo/magphysParallel/output-legacyExt/* .
```
# run script to extract results 
```
python ~/github/virgoseds/python/gatherMagphys.py --help
usage: gatherMagphys.py [-h] [--plot] [--magdir MAGDIR] [--id ID]

Gather output from magphys.

optional arguments:
  -h, --help       show this help message and exit
  --plot           make plots of SED and pdf histograms. This increases the
                   execution time A LOT!!! Default is false.
  --magdir MAGDIR  directory to grab the magphys results from. the default is
                   HOMEDIR+research/Virgo/maphys/magphysParallelGrawp/output/
  --id ID          identifier for output table, like nozband or legacyExt or
                   salimExt

```
This creates a magphys file with the current date in the vf_v2 directory.  The `write_subtables_v2.py` should be updated to include the most recent files.  The program will merge the N and S catalogs, using the z-band data in the S but not in the N.  The output `vf_v2_magphys_legacyExt_mergedNS.fits` can then be integrated into the `readtablesv2.py` program.


I usually run this a bunch of times while the results are coming in WITHOUT the plot flag.  

```
python ~/github/virgoseds/python/gatherMagphys.py --magdir research/Virgo/magphys/magphysParallelGrawp/output-noext/ 
```

### For Legacy Extinction

```
python ~/github/virgoseds/python/gatherMagphys.py --magdir research/Virgo/magphys/magphysParallelGrawp/output-legacyExt/ --id legacyExt
```

### For Legacy Extinction with no z-band:
```
python ~/github/virgoseds/python/gatherMagphys.py --magdir research/Virgo/magphys/magphysParallelGrawp/output-nozband-legacyExt/ --id nozband_legacyExt
```

### For Salim Extinction
```
python ~/github/virgoseds/python/gatherMagphys.py --magdir research/Virgo/magphys/magphysParallelGrawp/output-salimExt/ --id salimExt
```

# visualizing the results
Once the run is finished, I run `gatherMagphys.py` again with the `--plot` option.  This takes a while to generate the plots for all of the galaxies, so be patient.


```
python ~/github/virgoseds/python/gatherMagphys.py --plot --magdir research/Virgo/magphys/magphysParallelGrawp/output-nozband-legacyExt/ --id nozband-legacyExt
```

# Plotting SEDs and PDFs

<div class="alert alert-block alert-info">
<b>NOTE:</b> This will require matplotlib 3.4
</div>



```
conda install -c conda-forge matplotlib==3.4.2
```

I have added a function in sedFunctions.magphys_sed.plot_sed_pdfs().  This plots the SED and pdfs on one page, very similar to the idl program included with the magphys tarball.

An example figure (note chisq is unreastically low):
![VFID0052](https://github.com/rfinn/virgoseds/blob/main/webfigures/VFID0052-magphys-sed-pdfs.png)


# Stats for V3b catalog

Output from `gatherMagphys.py`

```
max directory =  6779
number processed =  6485
```
This indicates that `6485/6780 = 0.95649' or 95.6% of the sample has results from magphys.

In topcat, the stats on the `magphysFlag` column lists a mean of 0.95649, which is the same result (as it should be!).

# Building Webpages

*Add notes here*
