## Midas Gen Static Load Inputs

Txt script below is for seismic load only.

```
*STLDCASE    ; Static Load Cases
; LCNAME, LCTYPE, DESC
   DL   , D , Selfweight
   SDL-floor  , D , Super-imposed Dead load (floor)
   SDL-wall  , D , Super-imposed Dead load (wall)
   SDL-misc  , D , Super-imposed Dead load (misc)
   LL   , L , Live Load
   Lr   , LR, Roof live load
   Ex   , E , Earthquake load at x
   Ex + , E , Earthquake load at x (+ ecc)
   Ex - , E , Earthquake load at x (- ecc)
   Ey   , E , Earthquake load at z
   Ey + , E , Earthquake load at z (+ ecc)
   Ey - , E , Earthquake load at z (- ecc)

*USE-STLD, DL

*SELFWEIGHT    ; Self Weight
; X, Y, Z, GROUP
0, 0, -1, 

; End of data for load case [DL] -------------------------

*LOADTOMASS    ; Load to Mass
; DIR, bNODAL, bBEAM, bFLOOR, bPRES, GRAV
; LCNAME1, FACTOR1, LCNAME2, FACTOR2, ...   ; from line 1
   XYZ, YES, YES, YES, YES, 9.806
   DL, 1, SDL-floor, 1, SDL-misc, 1, LL, 0.25
```