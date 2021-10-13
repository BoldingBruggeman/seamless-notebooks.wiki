We gather here the definitions of indicators, and related properties. Note that the same indicators are used for the *Observability* and the *Parameter* experiments. 

# Summary Table

| Indicator                                      | short ref     | Units            |
|------------------------------------------------|---------------|------------------|
| Non-living particulate organic carbon          |  nlpoc        | mmolC/m²         |
| Trophic Efficiency                             |  troph        | -                |
| Net Primary Production                         |  npp          | mmolC/m²/d       |
| pH                                             |  pH           | -                |
| O2                                             |  O2           | mmolO2/m³        |
| Large Phytoplankton Dominance                  |  lpr          | -                |
| Maximum CHL concentration in the upper 5m      |  chlMax5      | mg CHl/m³        |
| Maximum CHL concentration between 10 and 150m  |  chlMax5_150  | mg CHl/m³        |
| Day of the Maximum CHL concentration above 5 m |  TchlMax      | day of the year  |
| Maximum CHL concentration in the upper 5m      |  ZchlMax      | m                |

# Details

## Non-living particulate organic carbon

- definition : Sum of non living particulate organic carbon content
- spatial : ...
- temporal : ...
- python formula : (([**MODEL_DEF**]*h)[:,145:].sum(axis=1)/h[:,145:].sum(axis=1)).mean(axis=0)
- units : mmolC/m²
- long ref : non-living_particulate_organic_carbon
- short ref : nlpoc
- MODEL_DEF: 
    - PISCES : 1e6*(gom_c+pom_c)
    - ERGOM : msi_ergom1_dd (units mmol n/m3)
    - BFM :
    - ERSEM : 
    - ECOSMO : 

## Trophic Efficiency

- definition : Ratio (Zoo Biomass) / (Phyto Biomass)
- spatial : ...
- temporal : ...
- python formula : ([**MODEL_DEF_ZOO**]*h)[:,145:].sum(axis=1).mean(axis=0)/([**MODEL_DEF_PHY**]*h)[:,145:].sum(axis=1).mean(axis=0)
- units : -
- long ref : trophic_efficiency
- short ref : troph
- MODEL_DEF :
    - PISCES : 
        - PHY : (dia_c+phy_c) 
        - ZOO : (zoo_c+mes_c)
    - ERGOM  :
        - PHY : (msi_ergom1_pp+msi_ergom1_ff+msi_ergom1_bb)  (units mmol n/m3)
        - ZOO : (msi_ergom1_zz) (units mmol n/m3)
    - BFM  :
    - ERSEM  : 
- ECOSMO def : 

## Net Primary Production

- definition : Net Primary Production
- spatial : ...
- temporal : ...
- python formula : ([**MODEL_DEF**]*h)[:,145:].sum(axis=1).mean(axis=0)
- units : mmolC/m²/d
- long ref : net_primary_production
- short ref : npp
- MODEL_DEF :
    - PISCES : 86400.0\*1.0e3\*12.0*(phy_PPPHY+dia_PPPHY)
    - ERGOM : msi_ergom1_NCP? or msi_ergom1_NPR? (units mmol n/m3/d)
    - BFM :
    - ERSEM : 
    - ECOSMO : 

## pH

- definition : pH , total scale
- spatial : ...
- temporal : ...
- python formula : (([**MODEL_DEF**]*h)[:,145:].sum(axis=1)/h[:,145:].sum(axis=1)).mean(axis=0)
- units : -
- long ref : pH
- short ref : pH
- MODEL_DEF : 
    - PISCES : carbonate_PH
    - ERGOM  : O3_pH
    - BFM  :
    - ERSEM  : 
    - ECOSMO  : 

## Oxygen

- definition : Oxygen concentration
- spatial : ...
- temporal : ...
- python formula : (([**MODEL_DEF**]*h)[:,145:160].sum(axis=1)/h[:,145:160].sum(axis=1)).mean(axis=0)
- units : mmolO2/m³
- long ref : O2
- short ref : O2
- MODEL_DEF :
    - PISCES : 1.0e6\*(oxy_O2)
    - ERGOM  : msi_ergom1_o2
    - BFM    :
    - ERSEM  : 
    - ECOSMO : 

## Large Phytoplankton Dominance

- definition : ratio (large phyto) / (total phyto)
- spatial : ...
- temporal : ...
- python formula : ([**MODEL_DEF_LARGE**]*h)[:,145:].sum(axis=1).mean(axis=0)/([**MODEL_DEF_TOTAL**]*h)[:,145:].sum(axis=1).mean(axis=0)
- units : -
- long ref : large_over_all_phytoplankton
- short ref : lpr
- MODEL_DEF :
    - PISCES :
        - LARGE: dia_c
        - TOTAL: dia_c+phy_c
    - ERGOM  :
        - LARGE: msi_ergom1_pp (units mmol n/m3)
        - TOTAL: msi_ergom1_pp+msi_ergom1_ff+msi_ergom1_bb (units mmol n/m3)
    - BFM    :
    - ERSEM  : 
    - ECOSMO : 

## Maximum CHL concentration in the upper 5m

- definition : ...
- spatial : ...
- temporal : ...
- python formula : ( cumsum (( [**MODEL_DEF**] *h)[:,199:].sum(axis=1)/h[:,199:].sum(axis=1))[3:]/3.0 - cumsum (([**MODEL_DEF**]*h)[:,199:].sum(axis=1)/h[:,199:].sum(axis=1))[:-3]/3.0 ).max(axis=0)
- units : mg Chl/m³
- long ref : chl_max_in_5m
- short ref : chlMax5
- MODEL_DEF :
    - PISCES : total_chlorophyll_calculator_result
    - ERGOM :  msi_ergom1_pp+msi_ergom1_ff+msi_ergom1_bb (units mmol n/m3)
    - BFM :
    - ERSEM : 
    - ECOSMO : 

## Maximum CHL concentration between 10 and 150m

- definition : ...
- spatial : ...
- temporal : ...
- python formula : ([**MODEL_DEF**])[:,152:192].mean(axis=0).max(axis=0)
- units : mg Chl/m³
- long ref : chl_max_in_10m_to_150m
- short ref : chlMax5_150
- MODEL_DEF :
    - PISCES : total_chlorophyll_calculator_result
    - ERGOM : msi_ergom1_pp+msi_ergom1_ff+msi_ergom1_bb (units mmol n/m3)
    - BFM :
    - ERSEM : 
    - ECOSMO : 

## Day of the Maximum CHL concentration above 5 m

- definition : ...
- spatial : ...
- temporal : ...
- python formula : ( cumsum ((([**MODEL_NAME**])*h)[:,199:].sum(axis=1)/h[:,199:].sum(axis=1))[3:]/3.0 - cumsum ((([**MODEL_NAME**])*h)[
:,199:].sum(axis=1)/h[:,199:].sum(axis=1))[:-3]/3.0 ).argmax(axis=0)
- units : day of the year
- long ref : timing_of_chl_max_in_5m
- short ref : TchlMax
- MODEL_DEF :
    - PISCES : total_chlorophyll_calculator_result
    - ERGOM : msi_ergom1_pp+msi_ergom1_ff+msi_ergom1_bb (units mmol n/m3)
    - BFM :
    - ERSEM : 
    - ECOSMO : 

## DCM depth

- definition : ...
- spatial : ...
- temporal : ...
- python formula : ([**MODEL_DEF**])[:,152:192].mean(axis=0).argmax(axis=0)
- units : m
- long ref : depth_of_chl_max_in_10m_to_150m
- short ref : ZchlMax
- MODEL_DEF :
    - PISCES : total_chlorophyll_calculator_result
    - ERGOM : msi_ergom1_pp+msi_ergom1_ff+msi_ergom1_bb (units mmol n/m3)
    - BFM :
    - ERSEM : 
    - ECOSMO : 
