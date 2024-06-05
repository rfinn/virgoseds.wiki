# Updates to fit_sed.f
On grawp
```
cd software/magphysCB07-BC03libs/
module load gnu9
module load Python3
```
From Elisabete da Cunha

Make the following edits to fit_sed.f
```
parameter (nbinmax1=1500,nbinmax2=150) -> replace nbinmax1=2500,nbinmax2=250

data a_min/7./,a_max/13.0025/,da/0.005/   -> replace a_min/7./ with a_min/3./ 

data sfr_min/-3./,sfr_max/3.5005/,dsfr/0.005/ -> replace  sfr_min/-3./ with  sfr_min/-8./

while you’re at it, you might want to replace dssfr/0.05/ with dssfr/0.005/ (an old typo my student found the other day; it only matters if you use the best-fit specific SFR)

Then, look for the line "c     New histogram parameters”. Below that, replace: 

sfr_min=-3. with sfr_min=-8.

a_min=7. with a_min= 3.
```

# Compiling new code

```
module purge
module load gnu9
rm *.o
make all
```

I get the following output, including errors at the end:
```
rfinn@grawp:~/software/magphysCB07-BC03libs> make all
make public_utilities.a
make[1]: Entering directory '/home/siena.edu/rfinn/software/magphysCB07-BC03libs'
gfortran -std=legacy -ffixed-line-length-none -c make_zgrid.f
gfortran -std=legacy -ffixed-line-length-none -c get_optic_colors.f
filter.dec:28:23:

  common /c_filter/ iread,jread,ireset,zlast,nf,ltot,ni,nl,np,fid,r
                       1
Warning: Padding of 1 bytes required before 'r' in COMMON 'c_filter' at (1); reorder elements or use -fno-align-commons [-Walign-commons]
filter.dec:28:23:

  common /c_filter/ iread,jread,ireset,zlast,nf,ltot,ni,nl,np,fid,r
                       1
Warning: Padding of 1 bytes required before 'r' in COMMON 'c_filter' at (1); reorder elements or use -fno-align-commons [-Walign-commons]
gfortran -std=legacy -ffixed-line-length-none -c get_infrared_colors.f
filter.dec:28:23:

  common /c_filter/ iread,jread,ireset,zlast,nf,ltot,ni,nl,np,fid,r
                       1
Warning: Padding of 1 bytes required before 'r' in COMMON 'c_filter' at (1); reorder elements or use -fno-align-commons [-Walign-commons]
filter.dec:28:23:

  common /c_filter/ iread,jread,ireset,zlast,nf,ltot,ni,nl,np,fid,r
                       1
Warning: Padding of 1 bytes required before 'r' in COMMON 'c_filter' at (1); reorder elements or use -fno-align-commons [-Walign-commons]
gfortran -std=legacy -ffixed-line-length-none -c fit_sed.f
fit_sed.f:469:57:

          call get_histgrid(dfmu,fmu_min,fmu_max,nbin_fmu,fmu_hist)
                                                         1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:471:53:

          call get_histgrid(dmu,mu_min,mu_max,nbin_mu,mu_hist)
                                                     1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:473:53:

          call get_histgrid(dtv,tv_min,tv_max,nbin_tv,tv_hist)
                                                     1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:475:61:

          call get_histgrid(dssfr,ssfr_min,ssfr_max,nbin_ssfr,ssfr_hist)
                                                             1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:477:57:

          call get_histgrid(dsfr,sfr_min,sfr_max,nbin_sfr,sfr_hist)
                                                         1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:479:49:

          call get_histgrid(da,a_min,a_max,nbin_a,a_hist)
                                                 1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:481:56:

          call get_histgrid(dldust,ld_min,ld_max,nbin_ld,ld_hist)
                                                        1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:484:14:

      +        fmuism_hist)
              1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:486:60:

          call get_histgrid(dtbg,tbg1_min,tbg1_max,nbin_tbg1,tbg1_hist)
                                                            1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:488:60:

          call get_histgrid(dtbg,tbg2_min,tbg2_max,nbin_tbg2,tbg2_hist)
                                                            1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:490:53:

          call get_histgrid(dxi,xi_min,xi_max,nbin_xi,xi_hist)
                                                     1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:492:53:

          call get_histgrid(dmd,md_min,md_max,nbin_md,md_hist)
                                                     1
Warning: Actual argument contains too few elements for dummy argument 'vout' (2500/5000) at (1) [-Wargument-mismatch]
fit_sed.f:1081:45:

       call get_histgrid(delta,min,max2,nbin2,hist2)
                                             1
Warning: Actual argument contains too few elements for dummy argument 'vout' (200/5000) at (1) [-Wargument-mismatch]
gfortran -std=legacy -ffixed-line-length-none -c read_optilib_bin.f
gfortran -std=legacy -ffixed-line-length-none -c read_irlib_bin.f
ar ruv public_utilities.a make_zgrid.o get_optic_colors.o get_infrared_colors.o fit_sed.o read_optilib_bin.o read_irlib_bin.o
r - make_zgrid.o
r - get_optic_colors.o
r - get_infrared_colors.o
r - fit_sed.o
r - read_optilib_bin.o
r - read_irlib_bin.o
ranlib public_utilities.a
make[1]: Leaving directory '/home/siena.edu/rfinn/software/magphysCB07-BC03libs'
make make_zgrid get_optic_colors get_infrared_colors fit_sed
make[1]: Entering directory '/home/siena.edu/rfinn/software/magphysCB07-BC03libs'
make[1]: Warning: File 'public_utilities.a' has modification time 7 s in the future
gfortran -std=legacy -ffixed-line-length-none make_zgrid.f ./public_utilities.a -o make_zgrid
/opt/scinet-software/anaconda3/bin/../lib/gcc/x86_64-conda-linux-gnu/7.5.0/../../../../x86_64-conda-linux-gnu/bin/ld: /opt/scinet-software/anaconda3/bin/../x86_64-conda-linux-gnu/sysroot/lib/../lib/libgfortran.so: undefined reference to `secure_getenv@GLIBC_2.17'
/opt/scinet-software/anaconda3/bin/../lib/gcc/x86_64-conda-linux-gnu/7.5.0/../../../../x86_64-conda-linux-gnu/bin/ld: /opt/scinet-software/anaconda3/bin/../x86_64-conda-linux-gnu/sysroot/lib/../lib/libgfortran.so: undefined reference to `clock_gettime@GLIBC_2.17'
collect2: error: ld returned 1 exit status
make[1]: *** [Makefile:10: make_zgrid] Error 1
make[1]: Leaving directory '/home/siena.edu/rfinn/software/magphysCB07-BC03libs'
make: *** [Makefile:32: all] Error 2

```

I don't remember seeing these error messages before.

All of the .o files are in place, so maybe I can ignore this?

# Testing One Galaxy
Running magphys on one galaxy to see what happens.  If this looks ok (similar results to prior run), then I will launch the full sample.
```
ls 0875/
0875.fit  filters.dat                 observations.dat               zlibs.dat
0875.sed  infrared_dce08_z0.0064.lbr  starformhist_cb07_z0.0064.lbr
```

The program will look for prior results, so I need to remove the previous output:
```
rfinn@grawp:~/research/Virgo/magphysParallel/output-legacyExt> rm 0875/*.lbr
rfinn@grawp:~/research/Virgo/magphysParallel/output-legacyExt> rm 0875/*.fit
rfinn@grawp:~/research/Virgo/magphysParallel/output-legacyExt> rm 0875/*.sed
rfinn@grawp:~/research/Virgo/magphysParallel/output-legacyExt> python /home/siena.edu/rfinn/github/virgoseds/python/run1magphys.py 0875
```

Results are the same as for the previous run, so this seems to be operating ok!