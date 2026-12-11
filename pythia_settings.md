
# Pythia settings for production of polarized and unpolarized Z->tautau decays

## `MyPythia8Simul_Main.cmnd`:  

### Z to tau tau only  
WeakSingleBoson:ffbar2gmZ = on  
24:onMode   = off  
23:onMode = off  
23:onIfAny = 15  
15:onMode = off  

### Choose unpolarized or polarized production (comment out lines for whichever you DON'T want)

### Unpolarized  
TauDecays:mode = 3  
TauDecays:tauPolarization = 0

### Polarized    
15:onIfMatch = 211 16 111  

### Cuts  
No invariant mass cuts on the Z (PhaseSpace:mHatMin, mHatMax)  
PhaseSpace:pTHatMin = 20  

## `MyPythia8Simul_PhysicsParameters.cmnd`:  

### ISR on, FSR off  
PartonLevel:ISR = on  
PartonLevel:FSR = off  

