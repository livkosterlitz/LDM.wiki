## Overview

The LDM Protocol has similarities to the Luria-Delbrück fluctuation experiment[<sup>*</sup>](http://dx.doi.org/10.1093/genetics/28.6.491) which is a method to estimate the mutation rate in the laboratory which relies on the stochasticity of mutations. Similarly, the LDM Protocol uses a similar framework to estimate the conjugation rate in the laboratory relying on the stochasticity of conjugation -- this is different from previous approaches which describe transconjugant dynamics as a deterministic process. 

We provide the following equation for calculating the conjugation rate in the laboratory:

> LDM Donor Conjugation Rate:        
> <img src="https://github.com/livkosterlitz/LDMprotocol/blob/main/Misc.%20Images/Lab%20Version%20LDM%20Equation.png" width="300">


>
The various phases of the protocol are designed to not only gather estimates of individual parameters in the above equation but is also a streamlined process to verify the modeling assumptions and ensure proper implementation. If certain assumptions are broken, we provide troubleshooting recommendations throughout. The protocol proceeds with three phases:
___________________________________________
### Phase I:   Validating Selection Scheme
The goal here is to establish basic growth characteristics of the individual strains of interest in the various growth conditions and mediums that will be used throughout. Selection of appropriate growth medium, inhibitory medium, incubation times, and initial densities is necessary for planning future aspects of the experiment.
1. Collecting Bacterial Growth Curves
> Ensures that the experimenter picks the appropriate incubation time to isolate each strain of interest in the intended period of growth. Typically this is exponential growth. This assay provides the experimenter with the target growth rate that needs to be maintained through the conjugation assay. We note that the modeling assumption is for a constant growth rate; therefore maintaining a maximum growth rate is not required.
>> Yields the target **ψ** for donors and recipients to be maintained through the conjugation assay
2. MIC Assays for Characterizing Strains
> Allows for the purposeful selection of antibiotic concentrations that enable an environment that is simultaneously selecting for transconjugant cells while also counterseletcing against both donor and recipient strains. This ideally yields a "0 extinction probability" for transconjugant cells, which at times is not possible given the donor or recipient background levels of resistance to a given antibiotic. If this is true, we can then use the calculated non-zero extinction probability  as a correction factor to be carried throughout further calculations in the protocol.
>> Yields the estimation for: **experimental parameters**, **extinction probability** <variable?>

________________________________________________

### Phase II:   Determining the Conjugation Window 
The goal here is to choose a combination of incubation time and initial donor/recipient cell densities such that the probability of a conjugation event occurring is between 0 and 1. This will allow the assumption of constant growth in the LDM modeling equation to be satisfied, and provide the framework for planning "target" times and densities for the actual execution of the LDM protocol.
1. Time and Density Screening Assay
> Allows for visualization of a non-zero and non-one probability of conjugation occurring through a short assay surveying various densities of donor and recipient cultures in exponential phase left to incubate for various times before transconjugant-selecting media is added. Since the assay contains multiple replicate wells of each treatment, a non-zero and non-one conjugation probability will be identifiable by a mixture of turbid and non-turbid wells: as all replicate wells being non-turbid or all replicate wells being turbid correspond to a conjugation probability of 0 or 1, respectively. 
>> Yields the estimation for:  **![F2]'** , **D<sup>'</sup><sub>0</sub>** , **R<sup>'</sup><sub>0</sub>** , **![F1]<sub>0</sub>**

____________________________________________________________

### Phase III:   Executing the LDM Conjugation Assay
The goal here is to collect experimental values for the remaining variables needed to use the LDM equation for estimating conjugation rate. By now, the previous steps should have provided target times and densities for donor and recipient cell manipulations, as well as concentration of selective media inclusions to ensure that the data provided from these experiments is validated and free of confounding factors.  
1. LDM Conjugation Assay
> By starting the cultures at known densities (as characterized by the growth curve for each strain used) and allowing them to reach a target density at which the cells will be in constant exponential growth (provided by the time and density screening assay), the mixing of donor and recipient cells in multiple replicates creates multiple conjugation mating assays. After incubation for various pre-determined time intervals, a large volume of transconjugant-selecting media added will: dilute the donor and recipient cultures enough to disrupt the formation of conjugation events, and select against any individual donors or individual non-conjugated recipient cell types. From further incubation and allowing populations of transconjugant cells (if present) to establish a population and render the replicate medium turbid, we can observe the proportion of non-turbid to turbid wells for a given time interval evaluated to provide an estimate for the rate of conjugation as outlined in the LDM equation provided (above). 
>> Yields the estimation for: **γ<sub>D</sub>** , **f** 
(correction factor for number of experimental volume units per mL. Recommended to use 1 mL volumes for ease, thus f = 1)


______________________________________________________


(something leftover from our 19Jan22 discussion):
[Validating selection scheme](Validating-selection-scheme)


[F1]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{P}
[F2]: http://chart.apis.google.com/chart?cht=tx&chl=\tilde{t}
