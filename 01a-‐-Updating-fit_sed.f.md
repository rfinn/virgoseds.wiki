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