## Overview
> The indented steps with gray text throughout the protocol are specific to the **training strains** BK450 and BK451, to provide a concrete example. All of the indentations need to be adapted to the specific strains of interest. 
>> All of the protocol steps are intended to be performed in a sterile environment (ie: within a sterile hood or within 6 inches of a flame) using proper sterile technique to avoid contamination and subsequent obscurity of results.

| Day | Steps | 
| :--- | :--- | 
| Day 1-2 | [Prepare bacterial cultures](#Prepare-bacterial-cultures) ([Step 1](#1) - [5](#5))| 
| Day 3 | [Collect bacterial growth curves](#Collect-bacterial-growth-curves) ([Step 6](#6)) <br /> [Estimate minimum inhibitory concentration](#Estimate-MIC) ([Step 7](#7))| 
| Day 4 | [Determine MIC](#Determine-MIC) ([Step 8](#8)) <br /> [Isolate the transconjugant](#Isolate-the-transconjugant) ([Step 9](#9)) <br /> [Analyze bacterial growth curves](#Analyze-bacterial-growth-curves) ([Step 10](#10))| 
| Day 5-6 | [Prepare bacterial cultures](#Prepare-bacterial-cultures) ([Step 11](#11) - [14](#14))| 
| Day 7 | [Seeding experiment in transconjugant-selecting medium](#Seeding-experiment) ([Step 15](#15) - [18](#18)) | 
| Day 8-12 | [Calculating the transconjugant establishment probability](#Establishment-probability) ([Step 19](#19)) | 


## Materials

* Petri dishes
* Pipette tips
* Microtiter plates
* Luria-Bertani (LB) broth
* Luria-Bertani (LB) agar
* Saline Buffer
* Freezer stocks for strains of interest
* Antibiotics for strains of interest

> * Tetracycline 
> * Streptomycin

## Equipment

* Pipettes
* Micro orbital plate shaker

## Protocol

### <a name="Prepare-bacterial-cultures"></a> **Prepare bacterial cultures** 

**_Day 1 timing: 5 min, overnight incubation_**

<a name="1"></a> 1. Start overnight cultures from freezer stocks of the donors (red) and recipients (blue) by adding 250 uL of LB medium to the designated wells in a standard microtiter plate according to the plate map. Supplement the donor culture medium with the appropriate selection to maintain the plasmid (red-medium). Surround the culture wells with sterile growth medium (yellow-medium) as contamination controls.
<p align="center">
<img width="400" src="https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/plate_map_overnight/Images/Plate_generic_overnight_map.png"> 
</p>  

> <a name="1.a"></a> 1.a. Add 250 μl of LB medium to designated wells in a standard microtiter plate according to the [plate map](https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/plate_map_overnight/Plate_map_overnight_cultures.pdf). Supplement the donor culture medium with Tetracycline (7.5 μg ml<sup>-1</sup> working concentration) to maintain the plasmid. 
>> * Avoid using the outer wells of the microtiter plate due to evaporation from these wells. 
>> * Avoid inoculating cultures in adjacent wells and surround the culture wells with sterile growth medium for contamination controls.

> <a name="1.b"></a> 1.b. Inoculate the donor (BK450) and the recipient (BK451) into the appropriate wells from each freezer stock using a sterile pipette tip.

<a name="2"></a> 2. Incubate cultures.

> <a name="2.a"></a> 2.a. Incubate the microtiter plate for 24 h at 37°C on a mini orbital shaker at 400rpm.

**_Day 2 timing: 5 min, overnight incubation_**

<a name="3"></a> 3. Transfer the donor and recipient cultures created in [Step 1](#1) by inoculating fresh growth medium. Supplement the donor culture medium with the appropriate selection to maintain the plasmid. 

> <a name="3.a"></a> 3.a. Add 247.5 μl of LB medium to designated wells in a standard microtiter plate according to the [plate map](https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/plate_map_transfers/Plate_map_transfer_cultures.pdf). Supplement the donor culture medium with Tetracycline (7.5 μg ml<sup>-1</sup> working concentration) to maintain the plasmid. 

> <a name="3.b"></a> 3.b. Transfer 2.5 μl (1:100 dilution) from the overnight donor and recipient cultures separately into the appropriate wells. 

<a name="4"></a> 4. Mix at a 1:1 ratio the donor and recipient cultures in [Step 1](#1) to create three replicate mating cultures (gray-shading). <br /> _Note: These mating cultures allow for plasmid conjugation between donors and recipients to create transconjugants. This will (1) verify that transconjugants can form in the liquid condition, and (2) generate the transconjugant strain that will verify the transconjugant-selecting conditions during the MIC assay._

<p align="center">
  <img width="400" src="https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/plate_map_transfers/Images/Plate_generic_transfer_map_.png">
</p>  

> <a name="4.a"></a> 4.a. Transfer 1.25 μl from the overnight donor cultures into the mating wells.

> <a name="4.b"></a> 4.b. Transfer 1.25 μl from the overnight recipient cultures into the same mating wells as [Step 4.a](#4.a).

<a name="5"></a> 5. Incubate cultures.

> <a name="5.a"></a> 5.a. Incubate the microtiter plate for 24 h at 37°C on a mini orbital shaker at 400rpm.

***

### <a name="Collect-bacterial-growth-curves"></a> **Collect bacterial growth curves** 

**_Day 3 timing: cycle between 5 min and 1 h incubations until last sampling time, overnight incubation_**

<a name="6"></a> 6. Collect bacterial growth curves for donors and recipients. <br /> _Note:  In the next phases of the protocol, the donors and recipient strains need to grow through the lag phase and be mixed in the exponential phase. The length of the lag phase may differ between donors and recipients._

* <a name="6.1"></a> 6.1. Dilute the donor, recipient, and mating cultures created on day 2 in [Step 3 and 4](#3) and inoculate a 96-well deepwell plate with the dilute cultures in the appropriate columns.

<p align="center">
  <img width="400" src="https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/collect_bacterial_growth_curves/Images/innoculate_bacterial_growth_plate.png">
</p>  

>> <a name="6.1.a"></a> 6.1.a. Prepare the donor and recipient cultures to be evaluated by diluting (1:1000) enough saturated overnight culture from [Step 3 and 4](#3) in sterile growth medium to obtain 100 μl for each time sample. <br /> _Note: 100 μl in a 96-well deepwell plate is the same conditions which will be used for the conjugation test; therefore this growth curve assay will provide information about the growth dynamics during the conjugation test._

>> <a name="6.1.b"></a> 6.1.b. Add 100 ul of diluted cultures to all wells in designated columns in the 96-well deepwell bacterial growth plate.

* <a name="6.2"></a> 6.2. Determine the culture density for the donor and the recipient cultures created in [Step 6.1](#6.1) at consistent time intervals, one time interval corresponds to one row in the microtiter plate. Repeat this step for each time sample. 

<p align="center">
  <img width="800" src="https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/collect_bacterial_growth_curves/Images/sampling_bacterial_growth_plate.png">
</p>  

>> <a name="6.2.a"></a> 6.2.a. Add 270 μl of sterile saline to designated wells in a standard microtiter plate. One column of dilutions is needed for each sample.

>> <a name="6.2.b"></a> 6.2.b. Add 30 ul of saturated culture (donor or recipient) into the first well in the corresponding column to create a 10<sup>-1</sup> concentrated culture by mixing extensively with the 270 μl of sterile saline to ensure a homogeneous solution. 

>> <a name="6.2.c"></a> 6.2.c. Tenfold serially dilute by taking 30 μl of the 10<sup>-1</sup> concentrated culture into the second well in the column to create a 10<sup>-2</sup> concentrated culture by mixing extensively with the 270 μl of sterile saline. This can be done in all columns simultaneously using a multichannel pipette. Repeat this step, using fresh tips each time, until the tenfold dilution gradient is complete. <br /> _Note: I typically mix each sample ten times per dilution to ensure complete mixing_.

>> <a name="6.2.d"></a> 6.2.d. Plate the appropriate dilutions by dispersing 100 μl of each dilution onto the appropriately marked agar growth plates according to the [plating scheme](https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/collect_bacterial_growth_curves/density_plating.pdf). Spread the dilution over the plate by shaking with beads or using a spreader. 

>> <a name="6.2.e"></a> 6.2.e. Incubate the plates overnight at 37°C to allow colonies to form. 

***

### <a name="Estimate-MIC"></a> **Estimate minimum inhibitory concentration (MIC)** 

**_Day 3 timing continued: 1 h, overnight incubation_**

<a name="7"></a> 7. Determine the minimum inhibitory concentration (MIC) for all cell types (donors, recipients, and transconjugants) using transconjugant selection (i.e., selection for recipient host and for donor plasmid). <br />_Note: The MIC needs to be in the growth format planned for the remaining phases (container, temperature, growth medium type, etc.) Since drug interaction effects can occur, it is not appropriate to assume that the MIC values established for two strains with a single selectable marker can be combined to yield conditions that will inhibit a strain with both selectable markers (i.e., the MIC for the donor and the recipient are not necessarily concentrations that will inhibit the transconjugants)._

* <a name="7.1"></a> 7.1. Create the MIC microtiter plate with a two-fold gradient of transconjugant-selecting medium. 

<p align="center">
  <img width="300" src="https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/estimate_minimum_inhibitory_concentration/Images/MIC_plate.png">
</p>  

>> <a name="7.1.a"></a> 7.1.a. Prepare the transconjugant-selecting medium to be evaluated, 60 μg/ml tetracycline (Tet) + 200 μg/ml streptomycin (Str), at 2X the concentration (120 μg/ml Tet + 400 μg/ml Str) by diluting enough Tet (15 mg/ml) and Str (100mg/ml) stock in sterile growth medium to obtain 500 μl for each MIC replicate. 

>> <a name="7.1.b"></a> 7.1.b. Add 1 ml of the 2X transconjugant-selecting medium to the first well in the each column of the 96-well deepwell plate, which will correspond to the highest concentration. 

>> <a name="7.1.c"></a> 7.1.c. Add 500 ul of sterile growth medium to all other sample wells in the 96-well deepwell plate.

>> <a name="7.1.d"></a> 7.1.d. Twofold serially dilute by taking 500 μl of the 2X concentrated culture from the first well into the second well in the column by mixing extensively with the 500 μl of sterile growth medium. This can be done in all columns simultaneously using a multichannel pipette. Repeat this step until the twofold dilution gradient is complete. <br /> _Note: the last well in each column is not included in the twofold dilution gradient and will be bacterial growth and sterile media controls._ <br /> _Note: I typically mix each sample ten times per dilution to ensure complete mixing._

* <a name="7.2"></a> 7.2. Dilute the donor, recipient, and mating cultures created in [Step 3 and 4](#3) and inoculate the MIC 96-well deepwell plate with the dilute cultures in the appropriate columns. <br /> _Note: If transconjugants are at too low of a percentage in the mating cultures, transconjugants may not get into the MIC plate if the dilution factor is too large. Thus, the MIC for the "transconjugant" may appear to be equal to the maximum MIC of the donors and recipients._

<p align="center">
  <img width="400" src="https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/estimate_minimum_inhibitory_concentration/Images/innoculated_MIC_plate.png">
</p>  

>> <a name="7.2.a"></a> 7.2.a. Prepare the donor, recipient, and mating cultures to be evaluated by diluting (1:100) enough saturated overnight culture from [Step 3 and 4](#3) in sterile growth medium to obtain 500 μl for each MIC sample well. 

>> <a name="7.2.b"></a> 7.2.b. Add 500 ul of diluted cultures to all wells in designated columns in the MIC plate.

* <a name="7.3"></a> 7.3. Incubate the MIC microtiter plate. 

<p align="center">
  <img width="400" src="https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/estimate_minimum_inhibitory_concentration/Images/incubated_MIC_plate.png">
</p>  

>> <a name="7.3.a"></a> 7.3.a. Incubate the microtiter plate for 24 h at 37°C on a mini orbital shaker at 400rpm.


***

### <a name="Determine-MIC"></a> **Determine MIC** 

**_Day 4 timing: 30 min_**

<a name="8"></a> 8. Calculate the transconjugant selection MIC for each cell type by analyzing the MIC microtiter plate created in [Step 7](#7) <br /> _Note: The transconjugant-selecting concentration to be chosen for the next phase of the protocol should be below the MIC for transconjugants and above the MIC for the donors and the recipients._

> <a name="8.a"></a> 8.a. [Record the turbidity](https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/estimate_minimum_inhibitory_concentration/analyzed_MIC_data.pdf) information from the MIC plate. 

> <a name="8.b"></a> 8.b. Analyze the turbidity data to select the transconjugant-selecting medium concentration, Tet 7.5 μg/ml : Str 25 μg/ml. 

***

### <a name="Isolate-the-transconjugant"></a> **Isolate the transconjugant** 

**_Day 4 timing continued: 30 min_**

<a name="9"></a> 9. Isolate a transconjugant clone from the analyzed MIC plate [Step 8](#8) using a turbid mating culture well with an antibiotic concentration that is above the MIC of donors and recipients. <br /> _Note: Since this well is above the MIC of donors and recipients, it will be dominated by transconjugants and therefore easy to isolate by dilution plating onto transconjugant-selecting medium._

> <a name="9.a"></a> 9.a. Add 270 ul of sterile saline to designated wells in a standard microtiter plate. One row of dilutions is needed to isolate a transconjugant. 

> <a name="9.b"></a> 9.b. Add 30 ul of saturated culture from an appropriate turbid mating culture into the first well in the dilution series to create a 10<sup>-1</sup> concentrated culture by mixing extensively with the 270 ul of sterile saline to ensure a homogeneous solution. 

> <a name="9.c"></a> 9.c. Tenfold serially dilute by taking 30 μl of the 10<sup>-1</sup> concentrated culture into the second well in the column to create a 10<sup>-2</sup> concentrated culture by mixing extensively with the 270 μl of sterile saline. Repeat this step, using fresh tips each time, until the tenfold dilution gradient is complete. <br /> _Note: I typically mix each sample ten times per dilution to ensure complete mixing_.

> <a name="9.d"></a> 9.d. Plate an appropriate dilution by dispersing 100 μl of the dilution onto transconjugant-selecting agar growth plates. Spread the dilution over the plate by shaking with beads or using a spreader. 

> <a name="9.e"></a> 9.e. Incubate the plates overnight at 37°C to allow colonies to form. 

***

### <a name="Analyze-bacterial-growth-curves"></a> **Analyze bacterial growth curves** 

**_Day 4 timing continued: 2 h_**

<a name="10"></a> 10. Calculate the length of the lag phase for the donor and the recipient strains.

> <a name="10.a"></a> 10.a. Count and [record](https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/collect_bacterial_growth_curves/Example_data/recorded_density_plating.pdf) the colony number and its corresponding dilution. 

> <a name="10.b"></a> 10.b. Calculate cell density (CFUs per ml) taking into account the dilution factor and the plating volume.

> <a name="10.c"></a> 10.c. [Analyze](https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/collect_bacterial_growth_curves/growth_curve_analysis.R) cell density to calculate growth rate and to [plot](https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/collect_bacterial_growth_curves/Plots/Growth_curve_figure.pdf) the cell density and growth rate overtime to determine the lag and exponential phase timing. 

<p align="center">
  <img width="800" src="https://github.com/livkosterlitz/LDM/blob/main/Wiki_Attachments/Validating_selection_scheme/collect_bacterial_growth_curves/Plots/Growth_curve_figure.png">
</p>  

***

### <a name="Prepare-bacterial-cultures"></a> **Prepare bacterial cultures** 

**_Day 5 timing: 5 min, overnight incubation_**

<a name="11"></a> 11. Start overnight cultures of the donors, recipients, and transconjugants. Supplement the donor and transconjugant culture medium with the appropriate selection to maintain the plasmid (red-medium). Surround the culture wells with sterile growth medium (yellow-medium) as contamination controls.

>>> Make an image for this plate map

> <a name="11.1"></a> 11.1. Add 250 μl of LB medium to designated wells in a standard microtiter plate according to the [plate map](). Supplement the donor and transconjugant culture medium with Tetracycline (7.5 μg ml<sup>-1</sup> working concentration) to maintain the plasmid. 

> <a name="11.2"></a> 11.2. Inoculate the donor (BK450) and the recipient (BK451) into the appropriate wells from each freezer stock using a sterile pipette tip.

> <a name="11.3"></a> 11.3. Inoculate the transconjugant into the appropriate well using either a colony from the transconjugant-selecting plate created in [Step 9](#9) or from a freezer stock (BK452) using a sterile pipette tip.

<a name="12"></a> 12. Incubate cultures.

> <a name="12.a"></a> 12.a. Incubate the microtiter plate for 24 h at 37°C on a mini orbital shaker at 400rpm.

**_Day 6 timing: 5 min, overnight incubation_**

<a name="13"></a> 13. Transfer the donor, recipient, and transconjugant cultures created in [Step 11](#11) by inoculating fresh growth medium. Supplement the donor and transconjugant culture medium with the appropriate selection to maintain the plasmid. 

>>> Make an image for this plate map

> <a name="13.a"></a> 13.a. Add 247.5 μl of LB medium to designated wells in a standard microtiter plate according to the [plate map](). Supplement the donor and transconjugant culture medium with Tetracycline (7.5 μg ml<sup>-1</sup> working concentration) to maintain the plasmid. 

> <a name="13.b"></a> 13.b. Transfer 2.5 μl (1:100 dilution) from the overnight donor, recipient, and transconjugant cultures separately into the appropriate wells. 
  
<a name="14"></a> 14. Incubate cultures.

> <a name="14.a"></a> 14.a. Incubate the microtiter plate for 24 h at 37°C on a mini orbital shaker at 400rpm.

***

### <a name="Seeding-experiment"></a> **Seeding experiment in transconjugant-selecting medium** 

**_Day 7 timing: 120 min, overnight incubation_**

<a name="15"></a> 15. Prepare the control deep-well plate containing no transconjugant-selecting medium.

> <a name="15.a"></a> 15.a. Add 950 ul of growth medium to all wells in the deep-well microtiter plate.

<a name="16"></a> 16. Prepare the two experimental deep-well plates containing transconjugant-selecting medium. <br /> _Note: One plate will contain only the seeded transconjugants and the other will be supplemented with donors and recipients to more closely capitulate the end of the mating assay when the transconjugant-selecting medium is added during the LDM conjugation assay. If more than one transconjugant seeding density will be screened, scale the volumes and the number of deep-well plates appropriately._

* <a name="16.1"></a> 16.1 Add the transconjugant-selecting medium to both experimental plates. 

>> <a name="16.1.a"></a> 16.1.a. Prepare 200 ml of the transconjugant-selecting medium at the target concentration. 

>> <a name="16.1.b"></a> 16.1.b. Add 900 ul of transconjugant-selecting medium to all wells in both deep-well plates.  

* <a name="16.2"></a> 16.2. Add diluted donor and recipients cultures to the appropriate experimental plates.

>> <a name="16.2.a"></a> 16.2.a. Create 2.5 ml of diluted culture for both the donors and recipients to fill the appropriate deep-well plate.

>> <a name="16.2.b"></a> 16.2.b. Add 25 ul of diluted donor to each well in the appropriate deep-well plate. Repeat this step with the diluted recipient. 

>> <a name="16.2.c"></a> 16.2.c. Add 50 ul of growth medium to the other experimental deep-well plate not supplemented with donor and recipient cultures to obtain a final volume of 950ul per well. 

<a name="17"></a> 17. Seed all deep-well plates with diluted transconjugants. 

> <a name="17.a"></a> 17.a Dilute transconjugant culture using a high-dilution factor. <br /> _Note: 100 ml of diluted transconjugant culture is needed for each deep-well plate tested. This will be a 300 ml minimum._

> <a name="17.b"></a> 17.b Add 100 ul of diluted transconjugant culture to each well in the corresponding deep-well microtiter plate._

<a name="18"></a> 18. Incubate the seeded deep-well plates. 

> <a name="18.a"></a> 18.a Incubate the deep-well plates for 5 days (or until stabilized growth) at 37°C on a mini orbital shaker at 400rpm._

### <a name="Establishment-probability"></a> **Calculating the transconjugant establishment probability** 

**_Day 8-12 timing: 30 min, continued incubation_**

<a name="19"></a> 19. Calculate the transconjugant establishment probability for the transconjugant-selecting medium conditions.

> <a name="19.a"></a> 19.a Record the turbidity information of each deep-well plate every day for 5 days.

> <a name="19.b"></a> 19.b Calculate the establishment probability.







