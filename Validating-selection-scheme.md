## Overview

| Day | Steps | 
| :--- | :--- | 
| Day 1 | [Preparation of bacterial cultures](#Preparation-of-bacterial-cultures) ([Step 1](#1) - [5](#5))| 
| Day 2 | [Estimate minimum inhibitory concentration](#Estimate-MIC) ([Step 6](#6)) <br /> [Collect bacterial growth curves](#Collect-bacterial-growth-curves) | 
| Day 3 | [Calculate bacterial growth curves] <br /> [Determine MIC]| 

## Protocol

<a name="Preparation-of-bacterial-cultures"></a> **Preparation of bacterial cultures** _Timing: 2 d (5 min, overnight incubation, 5 min, overnight incubation)_

<a name="1"></a> 1. Start overnight cultures from freezer stocks of the donors (red) and recipients (blue). Supplement the donor culture medium with the appropriate selection to maintain the plasmid (red-medium). Surround the culture wells with sterile growth medium (yellow-medium) as contamination controls.
<p align="center">
<img width="400" src="https://github.com/livkosterlitz/LDMprotocol/blob/main/Validating_selection_scheme/plate_map_overnight/Images/Plate_generic_overnight_map.png"> 
</p>  

> <a name="1.a"></a> 1.a. Add 250 μl of LB medium to designated wells in a standard microtiter plate according to the [plate map](https://github.com/livkosterlitz/LDMprotocol/blob/main/Validating_selection_scheme/plate_map_overnight/Plate_map_overnight_cultures.pdf). Supplement the donor culture medium with Tetracycline (7.5 μg ml<sup>-1</sup> working concentration) to maintain the plasmid. 
>> * Avoid using the outer wells of the microtiter plate due to evaporation from these wells. 
>> * Avoid inoculating cultures in adjacent wells and surround the culture well with the sterile medium as contamination controls.
> <a name="1.b"></a> 1.b. Inoculate the donor (BK450) and the recipient (BK451) into the appropriate wells from each freezer stock using a sterile pipette tip.

<a name="2"></a> 2. Incubate cultures.

> <a name="2.a"></a> 2.a. Incubate the microtiter plate for 24 h at 37°C on a mini orbital shaker at 400rpm.

<a name="3"></a> 3. Transfer the donor and recipient cultures created in [Step 1](#1) by inoculating fresh growth medium. Supplement the donor culture medium with the appropriate selection to maintain the plasmid. 

> <a name="3.a"></a> 3.a. Add 247.5 μl of LB medium to designated wells in a standard microtiter plate according to the [plate map](https://github.com/livkosterlitz/LDMprotocol/blob/main/Validating_selection_scheme/plate_map_transfers/Plate_map_transfer_cultures.pdf). Supplement the donor culture medium with Tetracycline (7.5 μg ml<sup>-1</sup> working concentration) to maintain the plasmid. 

> <a name="3.b"></a> 3.b. Transfer 2.5 μl (1:100 dilution) from the overnight donor and recipient cultures seperately into the appropriate wells. 

<a name="4"></a> 4. Mix at a 1:1 ratio the donor and recipient cultures in [Step 1](#1) to create three replicate mating cultures (gray-shading). <br /> _Note: These mating cultures allow for plasmid conjugation between donors and recipients to create transconjugants. This will (1) verify that transconjugants can form in the liquid condition, and (2) generate the transconjugant strain that will verify the transconjugant-selecting conditions during the MIC assay._

<p align="center">
  <img width="400" src="https://github.com/livkosterlitz/LDMprotocol/blob/main/Validating_selection_scheme/plate_map_transfers/Images/Plate_generic_transfer_map_.png">
</p>  

> <a name="4.a"></a> 4.a. Transfer 1.25 μl from the overnight donor cultures into the mating wells.

> <a name="4.b"></a> 4.b. Transfer 1.25 μl from the overnight recipient cultures into the same mating wells as [Step 4.a](#4.a).

<a name="5"></a> 5. Incubate cultures.

> <a name="5.a"></a> 5.a. Incubate the microtiter plate for 24 h at 37°C on a mini orbital shaker at 400rpm.

***

<a name="Estimate-MIC"></a> **Estimate minimum inhibitory concentration (MIC)** _Timing: ----- min_

<a name="6"></a> 6. Determine the minimum inhibitory concentration (MIC) for all cell types (donors, recipients, and transconjugants) using transconjugant selection (i.e., selection for recipient host and for donor plasmid). <br />_Note: The MIC needs to be in the growth format planned for the remaining phases (container, temperature, growth medium type, etc.) Since drug interaction effects can occur, it is not appropriate to assume that the MIC values established for two strains with a single selectable marker can be combined to yield conditions that will inhibit a strain with both selectable markers (i.e., the MIC for the donor and the recipient are not necessarily concentrations that will inhibit the transconjugants)._

* <a name="6.1"></a> 6.1. Create the MIC microtiter plate with a twofold gradient of transconjugant-selecting medium. 

<p align="center">
  <img width="300" src="https://github.com/livkosterlitz/LDMprotocol/blob/main/Validating_selection_scheme/estimate_minimum_inhibitory_concentration/Images/MIC_plate.png">
</p>  

>> <a name="6.1.a"></a> 6.1.a. Prepare the transconjugant-selecting medium to be evaluated, 60 μg/ml tetracycline (Tet) + 200 μg/ml streptomycin (Str), at 2X the concenctration (120 μg/ml Tet + 400 μg/ml Str) by diluting enough stock Tet (15 mg/ml) and Str (100mg/ml) in sterile growth medium to obtain 300 μl for each MIC replicate. 

>> <a name="6.1.b"></a> 6.1.b. Add 300 μl of the 2X transconjugant-selecting medium to the first well in the each column of the 96-well microtiter plate, which will correspond to the highest concentration. 

>> <a name="6.1.c"></a> 6.1.c. Add 150 ul of sterile growth medium to all other sample wells in the plate.

>> <a name="6.1.d"></a> 6.1.d. Twofold serially dilute by taking 150 μl of the 2X concentrated culture from the first well into the second well in the column by mixing extensively with the 150 μl of sterile growth medium. This can be done in all columns simultaneously using a multichannel pipette. Repeat this step until the twofold dilution gradient is complete. <br /> _Note: the last well in each column is not included in the twofold dilution gradient and will be bacterial growth and sterile media controls._ <br /> _Note: I typically mix each sample ten times per dilution to ensure complete mixing._

* <a name="6.2"></a> 6.2. Dilute the donor, recipient, and mating cultures created in [Step 3 and 4](#3) and inoculate the MIC plate with the dilute cultures in the appropriate columns. <br /> _Note: If transconjugants are at too low of a percentage in the mating cultures, a transconjugant may not get into the MIC microtiter plate if the dilution factor is too large. Thus, the MIC for the "transconjugant" may appear to be equal to the maximum MIC of the donors and recipients. In this case, a mating culture should be plated on transconjugant-selecting agar plates to isolate a transconjugant and then determine the MIC._

<p align="center">
  <img width="400" src="https://github.com/livkosterlitz/LDMprotocol/blob/main/Validating_selection_scheme/estimate_minimum_inhibitory_concentration/Images/innoculated_MIC_plate.png">
</p>  

* <a name="6.3"></a> 6.3. Incubate the MIC microtiter plate. 

<p align="center">
  <img width="400" src="https://github.com/livkosterlitz/LDMprotocol/blob/main/Validating_selection_scheme/estimate_minimum_inhibitory_concentration/Images/incubated_MIC_plate.png">
</p>  

***

<a name="Collect-bacterial-growth-curves"></a> **Collect bacterial growth curves** _Timing: ------ min_

<a name="7"></a> 7. 








***

<a name="6"></a> 6. Determine the overnight culture density for the donor and the recipient cultures created in [Step 4](#4).
* _Note: Gathering density information for the donors and the recipients can help the experimenter tailor the next phase of the assay most effectively._

> <a name="6.1"></a> 6.1. Add 270 μl of sterile saline to all wells in two columns in a standard microtiter plate, one column for diluting the donor culture and one column for the recipient culture. 

> <a name="6.2"></a> 6.2. Add 30 ul of saturated culture (donor and recipient) into the first well in the corresponding column to create a 10<sup>-1</sup> concentrated culture by mixing extensively with the 270 μl of sterile saline to ensure a homogeneous solution. 

> <a name="6.3"></a> 6.3. Tenfold serially dilute by taking 30 μl of the 10<sup>-1</sup> concentrated culture into the second well in the column to create a 10<sup>-2</sup> concentrated culture by mixing extensively with the 270 μl of sterile saline. This can be done in all columns simultaneously using a multichannel pipette. Repeat this step, using fresh tips each time, until the tenfold dilution gradient is complete. 
>> Note: I typically mix each sample ten times per dilution to ensure complete mixing.

> <a name="6.4"></a> 6.4. Plate 10<sup>-5</sup> and 10<sup>-6</sup> dilutions by dispersing 100 μl of each dilution onto the appropriate marked agar growth plates according to the [plating scheme](https://github.com/livkosterlitz/LDMprotocol/blob/main/Validating_selection_scheme/Collect_bacterial_densities/density_plating.pdf). Spread the dilution over the plate by shaking with beads or using a spreader. 

> <a name="6.5"></a> 6.5. Incubation the plates overnight at 37°C to allow colonies to form. 




