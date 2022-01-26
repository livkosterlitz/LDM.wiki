## Overview

The LDM Protocol derived its structure from the findings of the Luria-Delbrück fluctuation experiment[<sup>*</sup>](http://dx.doi.org/10.1093/genetics/28.6.491), which showed that a mutation event producing mutant cells is a stochastic process. Similarly, the method outlined in the LDM Protocol applies these dynamics to a conjugation event producing a transconjugant cell type -- this is different from previous approaches to describe transconjugant dynamics as a deterministic process. 

We provide the following equation for conjugation rate as determined through lab-gathered data:

> LDM Donor Conjugation Rate:        
> <img src="https://github.com/livkosterlitz/LDMprotocol/blob/main/Misc.%20Images/Lab%20Version%20LDM%20Equation.png" width="300">


>
The various phases of the protocol are designed to not only gather estimates of individual parameters in the above equation, but also to create a sequential process where checks are in place to confirm assumptions or determine specific ways in which to alter the parameters of the experiment itself (ie: conjugation window, antibiotic concentrations). We offer the following sequential framework to gather estimates of the equation components:
___________________________________________
### Phase I: Validating Selection Scheme
The goal here is to establish the basic parameters and growth characteristics of the individual strains of interest in the context of the growth conditions and mediums that will be used throughout. Selection of appropriate growth media, inhibitory media, incubation period, and initial densities is vital for accurately characterizing growth rates and planning future aspects of the experiment.
1. Collecting Bacterial Growth Curves
> Ensures that you are able to isolate your strain of interest while it undergoes exponential growth, which is the only time in the growth cycle where a cell can perform conjugation. Collecting these preliminary data also allows for the selection of a time in which a bacterial isolate will be in the exponential growth phase and maintain the same growth rate throughout the experimental assay. 
>> Yields the estimation for: **ψ** (as part of the calculation for density at a given time D<sub>t</sub> , R<sub>t</sub>, or T<sub>t</sub>)
2. MIC Assays for Characterizing Strains
> Allows for the purposeful selection of antibiotic concentrations that enable an environment that is simultaneously selecting for transconjugant cells while also counterseletcing against both donor and recipient strains. This ideally yields a "0 extinction probability" for transconjugant cells, which at times is not possible given the donor or recipient background levels of resistance to a given antibiotic. If this is true, we can then use the calculated non-zero extinction probability  as a correction factor to be carried throughout further calculations in the protocol.
>> Yields the estimation for: **experimental parameters**, **extinction probability** <variable?>

________________________________________________

### Phase II: Determining the Conjugation Window 
The goal here is to choose a combination of incubation time and initial donor/recipient cell densities such that the probability of a conjugation event occurring is between 0 and 1. This will allow the assumption of constant growth in the LDM modeling equation to be satisfied, and provide the framework for planning "target" times and densities for the actual execution of the LDM protocol.
1. Time and Density Screening Assay
> Allows for visualization of a non-zero and non-one probability of conjugation occurring through a short assay surveying various densities of donor and recipient cultures in exponential phase left to incubate for various times before transonjugant-selecting media is added. Since the assay contains multiple replicate wells of each treatment, a non-zero and non-one conjugation probability will be identifiable by a mixture of turbid and non-turbid wells, as either all non-turbid or all turbid wells correspond to a conjugation probability of 0 or 1, respectively. 
>> Yields the estimation for:  **t'** , **D<sup>'</sup><sub>0</sub>** , **R<sup>'</sup><sub>0</sub>**

____________________________________________________________

### Phase III: Executing the LDM Conjugation Assay
1. 
2.
3. 


 - [Validating selection scheme](Validating-selection-scheme#7)


******* where is that one page with the extremely detailed version of the protocol outline? I would love to reference steps there, but I think for simplicity's sake we should really focus on having one outline and not multiple to reference *********

(One idea I have is to create a place for justifications of steps/design of the protocol. Like a summary of steps and then a short blurb about the significance of each part as a whole. And what variables they provide in the overall equations)
****** also: make sure to link citations to claims like the Luria Delbruck findings
****** also: make sure to "center" equations with descriptions next to them (can't figure out how to do this)
