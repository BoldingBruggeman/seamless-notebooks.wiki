It'll be good to enable easy looping. 
Naming conventions are required for this, to be used in filenames, repository, etc..  

**Models**
- PISCES
- BFM
- ERGOM
- ERSEM
- ECOSMO

**Indicators**
-> see [the wiki](https://github.com/BoldingBruggeman/seamless-notebooks/wiki/Indicators)


**Observations**
- ocean_colour
- ...
**Observations Code **
- OC
- ARGO_CHL
- ARGO_NO3
- ARGO_O2
- ARGO_DIC
- ARGO_PO4
- ARGO_POC

**Sites**
- BATS
- L4

**Periods**
- JAN
- JUN

It is up to each user to follow these guidelines ..
Given the above we can use the following forms for:

* Setup directories : 
.../setups/*Model*\_*Site*\_*Period*, e.g
.../setups/**PISCES**\_**BATS**\_**JAN**

* XML filenames (in .../parsac/) : 
*Model*\_*Site*\_*Period*\_*Observation*_Observability.xml

* Summary file for observability :  
/g100_work/tra21_seamless/RESULTS_OBSERVABILITY/*Model*/*Model*\_*Site*\_*Period*\_*Observation*_Observability.txt

* Pickle files (given with the sampling command) : 
*Model*\_*Site*\_*Period*\_*Observation*_Observability.pickle

* Root folder for perturbed runs : 
/g100_work/tra21_seamless/*Model*/*Site*/*Period*/*Observation*/

* Summary file for observability
* XML filenames (in .../parsac/) : 
*Model*\_*Site*\_*Period*\_*Observation*_Observability.txt