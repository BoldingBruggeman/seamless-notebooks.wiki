We gather here the definitions of Observations set, and related properties.
Those are used for state perturbation experiments (*Observability*), as well as indicator in the **Parameter** experiments. 

# Summary Table

| Observation Set                                |  ref         |
|------------------------------------------------|--------------|
| Ocean Colour                                   |   OC         |
| Argo Chlorophyll                               |  ARGO_CHL    |
| Argo Nitrate                                   |  ARGO_NO3    |
| Argo O2                                        |  ARGO_O2     |
| Argo CO2                                       |  ARGO_DIC    |
| Argo POC                                       |  ARGO_POC    |

# Details

## Ocean Colour

- definition of related perturbation : Everything directly related to phytoplankton biomass, maintaining the ratios
- ref : OC
- ! In this case only, the perturbation is limited to the upper 100m (resp. 5m) for winter (resp. summer) experiments, using `maxdepth="..."` in the .xml files.
- Model (set of) variable(s) : 
    - PISCES :  dia_c, dia_ch, dia_fe, dia_si, phy_c, phy_ch, phy_fe
    - ERGOM :
    - BFM :
    - ERSEM : P?_*
    - ECOSMO : 

## Argo Chlorophyll

- definition of related perturbation : Everything directly related to phytoplankton biomass, maintaining the ratios
- ref : ARGO_CHL
- Model (set of) variable(s) : 
    - PISCES :  dia_c, dia_ch, dia_fe, dia_si, phy_c, phy_ch, phy_fe
    - ERGOM :
    - BFM :
    - ERSEM : P?_*
    - ECOSMO : 

## Argo Nitrate

- definition of related perturbation : Nitrate (+nitrite) concentration
- ref : ARGO_NO3
- Model (set of) variable(s) : 
    - PISCES :  no3_c
    - ERGOM :
    - BFM :
    - ERSEM : N3_n
    - ECOSMO : 

## Argo O2

- definition of related perturbation : Oxygen Concentration
- ref : ARGO_O2
- Model (set of) variable(s) : 
    - PISCES :  oxy_O2
    - ERGOM :
    - BFM :
    - ERSEM : O2_o
    - ECOSMO : 

## Argo CO2

- definition of related perturbation : Dissolved inorganic carbon
- ref : ARGO_DIC
- Model (set of) variable(s) : 
    - PISCES :  carbonate_DIC
    - ERGOM :
    - BFM :
    - ERSEM : O3_c
    - ECOSMO : 

## Argo POC

- definition of related perturbation : Slow sinking particulate organic carbon
- ref : ARGO_POC
- Model (set of) variable(s) : 
    - PISCES :  
    - ERGOM :
    - BFM :
    - ERSEM : R4_\*, R6_\*, Z6_\*, P2_\*, P3_\*, B1_\*
    - ECOSMO : 