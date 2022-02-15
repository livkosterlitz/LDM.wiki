## Overview

The LDM Protocol has similarities to the Luria-Delbrück fluctuation experiment[<sup>*</sup>](http://dx.doi.org/10.1093/genetics/28.6.491) which is a method to estimate the mutation rate in the laboratory which relies on the stochasticity of mutations. Similarly, the LDM Protocol uses a similar framework to estimate the conjugation rate in the laboratory relying on the stochasticity of conjugation -- this is different from previous approaches which describe transconjugant dynamics as a deterministic process. 

We provide the following equation for calculating the conjugation rate in the laboratory:

> LDM Donor Conjugation Rate:        
> <img src="https://github.com/livkosterlitz/LDMprotocol/blob/main/Misc.%20Images/Lab%20Version%20LDM%20Equation.png" width="300">


>
The various phases of the protocol are designed to not only gather estimates of individual parameters in the above equation but also a streamlined process to ensure proper implementation such as to verify the modeling assumptions. If certain assumptions are found to be broken in the experimental system, we provide troubleshooting recommendations throughout. The protocol proceeds with three phases:
___________________________________________
### Phase I:   Validating Selection Scheme
The goal here is to establish basic growth characteristics of the individual strains of interest in the various growth conditions and mediums that will be used throughout. Selection of appropriate growth medium, inhibitory medium, incubation times, and initial densities is necessary for planning future aspects of the experiment. The extinction probabilities for both liquid and solid mediums is also determined at this phase to account for all succeeding estimations of transconjugant populations observed.  
1. Collecting Bacterial Growth Curves
> Ensures that the experimenter picks the appropriate incubation time to isolate each strain of interest in the intended period of growth. Typically this is exponential growth. This assay provides the experimenter with the target growth rate that needs to be maintained through the conjugation assay. We note that the modeling assumption is for a constant growth rate; therefore maintaining a maximum growth rate is not required.
>> Provides the target **ψ** for donors and recipients to be maintained through the conjugation assay

2. MIC Assays for Characterizing Strains
> Allows for the purposeful selection of antibiotic concentrations that enable an environment that is simultaneously selecting for transconjugant cells while also counterseletcing against both donor and recipient strains. This ideally yields a zero extinction probability for transconjugant cells, which at times is not possible given the donor or recipient background levels of resistance to a given antibiotic. The selective agent concentrations chosen will be tested in the next step.
>> Provides MIC concentrations to be tested in verifying extinction probabilities (see below)

3. Verifying Extinction Probabilities 
> The recent findings of Alexander and MacLean[<sup>**</sup>](https://doi.org/10.1073/pnas.1919672117) suggest that even if a strain is characterized by a certain MIC, there is still a chance that in extremely low densities (ie: 1 cell) a transconjugant lineage will fail to establish and thus produce a non-turbid culture when incubated. Since a later assumption in the equation provided for estimating the conjugation rate is grounded in the idea that even a single transconjugant cell present in transconjugant-selecting medium can establish a population, we need to either confirm this assumption (by demonstrating an extinction probability of zero) or make the proper adjustments to the estimation (if a non-zero extinction probability is gathered) so that our results in subsequent experiments can be interpreted correctly.  
>> Provides the estimate for the transconjugant extinction probability in liquid and solid media **π<sub>x</sub>**
________________________________________________

### Phase II:   Determining the Conjugation Window 
The goal here is to choose a combination of incubation time and initial donor/recipient cell densities such that the probability of a conjugation event occurring is between 0 and 1. This assay also verifies the constant growth assumption is satisfied.
1. Time and Density Screening Assay
> Allows for visualization of a non-zero and non-one probability of conjugation occurring through a short assay surveying various densities of donor and recipient cultures in exponential phase left to incubate for various times before transconjugant-selecting medium is added. Since the assay contains multiple replicate wells of each treatment, a non-zero and non-one probability can be identified by a mixture of turbid and non-turbid wells: as all replicate wells being non-turbid or all replicate wells being turbid correspond to a conjugation probability of 0 or 1, respectively. 
>> Provides the target incubation time (**![F2]'**), the target initial donor density (**D<sup>'</sup><sub>0</sub>**), and the target initial recipient density (**R<sup>'</sup><sub>0</sub>**)

____________________________________________________________

### Phase III:   Executing the LDM Conjugation Assay
This is the conjugation assay where experimental measurements provide estimates for all of the variables to use the LDM equation for estimating the conjugation rate. By now, the previous steps provided the target incubation time and initial densities for donor and recipient cells, as well as the concentration for the transconjugant-selecting medium.  
1. LDM Conjugation Assay
> The basic approach is to inoculate many donor-recipient co-cultures and then, at the identified incubation time, add transconjugant-selecting medium (counterselection for donors and recipients) to determine the presence or absence of transconjugant cells in each co-culture. 
>> Provides an estimate for the conjugation rate **γ<sub>D</sub>**


______________________________________________________




[F1]: http://chart.apis.google.com/chart?cht=tx&chl=\hat{P}
[F2]: http://chart.apis.google.com/chart?cht=tx&chl=\tilde{t}
